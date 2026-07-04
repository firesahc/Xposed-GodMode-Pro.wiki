GodModePro 的架构采用 Client-Server 模式。规则编辑 UI 运行在目标 App 进程中，而规则存储和持久化运行在 SystemServer 进程中。两者通过 Binder IPC 通信，由 AIDL 定义接口契约。

---

## IPC 整体架构

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        目标 App 进程 (Client)                             │
│                                                                          │
│  ┌───────────────┐   ┌──────────────────────┐   ┌──────────────────┐     │
│  │ ViewController│   │  RuleServiceClient   │   │IGodModeManager   │     │
│  │ (UI 编辑)      │──▶│  (DCL 单例) [ipc]   │──▶│ (Stub.asInterface)│    │
│  └───────┬───────┘   └──────────────────────┘   └─────────┬────────┘     │
│          │                    ▲                           │              │
│          │                    │                      Binder IPC          │
│  ┌───────────────┐            │                           │              │
│  │ServiceObserver│────────────┘                           │              │
│  │(主线程桥接)[ipc]│  IObserver (2 回调)                   │              │
│  └───────────────┘                                        │              │
└───────────────────────────────────────────────────────────┼──────────────┘
                                                            │
┌───────────────────────────────────────────────────────────┼──────────────┐
│                 SystemServer 进程 (Server)                 │             │
│                                                           ▼              │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                   RuleServiceServer [control]                      │  │
│  │                      (IGodModeManager.Stub)                        │  │
│  │                                                                    │  │
│  │  ┌──────────────────┐  ┌────────────────────────────────────────┐  │  │
│  │  │PermissionEnforcer│  │      WorkflowOrchestrator              │  │  │
│  │  │(UID→包名校验)     │  │  (HandlerThread "work-thread")         │  │  │
│  │  └──────────────────┘  │  ┌─────────────────┐ ┌──────────────┐  │  │  │
│  │                        │  │RuleCacheManager │ │RulePersist   │  │  │  │
│  │                        │  │(ReentrantRead   │ │Manager       │  │  │  │
│  │                        │  │ WriteLock)      │ │(原子写入)     │  │  │  │
│  │                        │  │                 │ │(原子写入)     │  │  │  │
│  │                        │  ├─────────────────┤ ├──────────────┤  │  │  │
│  │                        │  │ObserverRegistry │ │              │  │  │  │
│  │                        │  │(RemoteCallback) │ │              │  │  │  │
│  │                        │  └─────────────────┘ └──────────────┘  │  │  │
│  │                        └────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐    │
│  │  磁盘 /data/misc/godmode/                                        │    │
│  │                                                                 │    │
│  │  toolbar_prefs.json                # 工具栏偏好                   │    │
│  │  com.example.app/                  # 按包名组织的规则目录           │    │
│  │  ├── com.example.app.rule         # JSON 规则文件                 │    │
│  │  ├── 1712345678.webp              # Bitmap 快照 (WebP 80% 质量)   │    │
│  │  └── ...                          # 更多图片文件                   │    │
│  └──────────────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## AIDL 接口设计

### IGodModeManager (服务端接口，15 个方法)

```aidl
package com.kaisar.xposed.godmode;

import com.kaisar.xposed.godmode.IObserver;
import com.kaisar.xposed.godmode.rule.AppRules;
import com.kaisar.xposed.godmode.rule.ActRules;
import com.kaisar.xposed.godmode.rule.RuleRecord;
import android.graphics.Bitmap;
import android.os.ParcelFileDescriptor;

interface IGodModeManager {

    // ── 连接检查 ──
    boolean hasLight();                              // 检测模块是否激活

    // ── 编辑模式控制 ──
    void setEditMode(boolean enable);                // 切换编辑模式
    boolean isInEditMode();                          // 查询编辑模式状态

    // ── 观察者注册 ──
    void addObserver(String packageName, in IObserver observer);
    void removeObserver(String packageName, in IObserver observer);

    // ── 规则查询 ──
    AppRules getAllRules();                          // 全部应用规则
    ActRules getRules(String packageName);           // 指定包规则

    // ── 规则写入 ──
    boolean writeRule(String packageName, in RuleRecord viewRule, in Bitmap bitmap);
    boolean updateRule(String packageName, in RuleRecord viewRule);

    // ── 规则删除 ──
    boolean deleteRule(String packageName, in RuleRecord viewRule);
    boolean deleteRules(String packageName);

    // ── 图片文件访问 ──
    ParcelFileDescriptor openImageFileDescriptor(String filePath);
    String saveImageFile(String packageName, in Bitmap bitmap);

    // ── 工具栏配置 ──
    String getToolbarHiddenItems();
    void setToolbarHiddenItems(String items);
}
```

### IObserver (客户端回调，2 个方法)

```aidl
package com.kaisar.xposed.godmode;

import com.kaisar.xposed.godmode.rule.ActRules;

interface IObserver {
    void onEditModeChanged(boolean enable);               // 编辑模式变更通知
    void onViewRuleChanged(String packageName, in ActRules actRules);  // 规则变更通知
}
```

### 传输设计要点

| 关注点 | 说明 |
|--------|------|
| **Bitmap 传输** | 通过 `in` 方向传递，AIDL 自动序列化到 Parcel。Binder 事务缓冲区有 1MB 限制，大图可能抛出 `TransactionTooLargeException`，由调用方负责缩放 |
| **RuleRecord 序列化** | 实现 `Parcelable` 接口，40 个字段平铺写入 Parcel，配合 `@SerializedName` 支持 Gson 持久化 |
| **ActRules 包装** | 本质是 `HashMap<String, List<RuleRecord>>` 的 Parcelable 包装，传输整个 Activity→规则列表映射 |
| **ParcelFileDescriptor** | 安全地在进程间传递文件句柄，避免整图通过 Binder 传输 |
| **BadParcelableException** | 客户端捕获 `RuntimeException` 兜底，服务端 Parcel 反序列化失败（如旧版类名残留）时静默返回空集合。此兜底现为通用安全网，不再关联特定类名迁移 |

---

## RuleServiceServer 中央端点

`RuleServiceServer` 继承 `IGodModeManager.Stub`，是服务端的中央控制器。它在 XServiceManager 注入的 SystemServer 进程中运行，通过 `"godmode"` 名称注册为系统级服务。

### 构造初始化

```java
public RuleServiceServer(Context context) {
    mLogger = Logger.getLogger("RuleServiceServer");
    mContext = context;
    mPermissionEnforcer = new PermissionEnforcer(context);
    mCacheManager = new RuleCacheManager(mGson, ...);
    mOrchestrator = new WorkflowOrchestrator(mGson, ..., mCacheManager,
        items -> mToolbarHiddenItems = items);
    Logger.setWriter((level, tag, msg, timestamp) -> {
        GodModeLog.write(level, "system_server", tag, msg, timestamp);
    });  // system_server 启用日志写入统一文件 godmodepro.log
    mStarted = true;
    mLogger.i("GMMService started, loading rules from /data/misc/godmode");
}
```

### AIDL 方法实现模式

每个 AIDL 方法在入口处调用 `mPermissionEnforcer.enforcePermission()` 进行权限校验，然后：

- **写操作** → 委托给 `mOrchestrator` 异步处理
- **查询操作** → 直接从 `mCacheManager` 读取缓存

```
┌─ AIDL 方法入口
│
├─ enforcePermission()  ← 权限校验（Binder 调用线程）
│   └─ 通过 ──▶ 业务逻辑
│   └─ 拒绝 ──▶ 抛 SecurityException
│
├─ 写操作 (writeRule / deleteRule 等)
│   └─ mOrchestrator.handleXxx()  ← 异步到 work-thread
│
└─ 查询操作 (getRules / getAllRules 等)
    └─ mCacheManager.getXxx()  ← 直接读缓存
```

---

## WorkflowOrchestrator Handler 编排

`WorkflowOrchestrator` 是整个服务端的异步调度核心。通过 `HandlerThread("work-thread")` 实现单线程队列处理，保证所有磁盘 I/O 和通知串行化。提供 `shutdown()` 方法用于释放工作线程资源：`removeCallbacksAndMessages(null)` + `quitSafely()`，由 `RuleServiceServer.shutdown()` 委托调用。

### 消息代码表（8 种）

| 常量 | 值 | 用途 |
|------|-----|------|
| `LOAD_RULES` | `0x00001` | 启动时加载磁盘规则 |
| `WRITE_RULE` | `0x00002` | 新增/覆盖规则 |
| `DELETE_RULE` | `0x00004` | 单条规则删除 |
| `DELETE_RULES` | `0x00008` | 清空某包全部规则 |
| `UPDATE_RULE` | `0x00010` | 更新规则（不含图片） |
| `CLEAN_OBSERVERS` | `0x00020` | 清理死亡观察者 |
| `CLEAN_ORPHANS` | `0x00040` | 清理孤儿图片 |
| `MSG_DEBOUNCE_WRITE` | `0x1000` | 防抖持久化写入（来自 RulePersistManager） |

### writeRuleAsync 两路分支（去链式消息）

```
writeRuleAsync(packageName, viewRule, snapshot)
  │
  ├─ 带快照分支:
  │   └─ 直接通过 Handler 发送 WRITE_RULE 消息
  │       └─ handleWriteRule() [work-thread 上执行]
  │           ├─ 1. 查询缓存中旧 imagePath（只读）
  │           ├─ 2. 删除旧图片文件
  │           ├─ 3. I/O: 保存新 Bitmap 为 .webp ← 失败则 return（缓存未修改，无需回滚）
  │           ├─ 4. 成功 → 更新缓存（applyRuleToCache，含新 imagePath）
  │           ├─ 5. 通知观察者 + safePersistRules() 持久化 JSON
  │           └─ 6. scheduleOrphanCleanup() 调度孤儿清理
  │
  └─ 无快照分支:
      ├─ 同步: mCacheManager.applyRuleToCache() 更新缓存（无 I/O 风险）
      ├─ 同步: 立即删除 cr.oldImagePath（旧截图文件，避免成为孤儿）
      └─ Handler → handleWriteRule() [work-thread]
          ├─ 通知观察者
          ├─ safePersistRules() 持久化 JSON
          └─ scheduleOrphanCleanup() 调度孤儿清理
```

**设计要点**：

- **带快照分支**：I/O（saveBitmap）先于缓存更新。如果 saveBitmap 失败，缓存未被修改，无需回滚。消除了旧架构中 saveBitmap 失败后缓存已更新但磁盘无数据的异步链断裂风险
- **无快照分支**：同步更新缓存（纯内存操作，无失败风险），异步做持久化
- **旧 UPDATE_IMAGE_PATH 已移除**：原架构走两步链式消息（WRITE_RULE → saveBitmap → UPDATE_IMAGE_PATH → updateCache），其中 UPDATE_IMAGE_PATH 消息被移除，合并为单 handler 执行
- 所有文件 I/O 和 IPC 通知仍在 work-thread 上执行，不阻塞 AIDL Binder 线程

---

## RuleCacheManager 线程安全

`RuleCacheManager` 使用 `synchronized` 关键字对 `mAppRulesCache` 的所有 CRUD 操作加锁。

### 规则替换合并策略

当 `applyRuleToCache()` 找到已存在的规则时（`isSameViewAs()` 匹配），不再直接覆盖替换。如果新规则中 `alias` 为 null 而旧规则中存在，保留旧值的 `alias` 字段，防止因某些路径（如 AIDL 传输）未携带辅助字段导致数据丢失。

### 同步锁范围

```java
synchronized (mAppRulesCache) {
    // 完整的事务性操作：查找 → 修改 → 序列化 → 快照
}
```

锁定范围是整个事务操作（非单方法），确保多步操作的原子性。

### 防御性拷贝

所有查询方法返回的都是深拷贝而非内部引用：

```java
ActRules getRules(String packageName) {
    synchronized (mAppRulesCache) {
        return mAppRulesCache.containsKey(packageName)
                ? snapshotActRules(mAppRulesCache.get(packageName))
                : new ActRules();
    }
}
```

- `getAllRules()` → 遍历 `mAppRulesCache` 逐项调用 `snapshotActRules()` 深拷贝（原为 `putAll` 浅拷贝，已被修复）
- `snapshotActRules()` → `RuleRecord.clone()` 深拷贝每条规则 + null 条目防护

**注意**：旧实现 `getAllRules()` 用 `putAll` 填充副本，内部 `List<RuleRecord>` 引用被共享，调用方可通过返回值修改缓存。当前已全部改为 `snapshotActRules()` 深拷贝。

### isSameViewAs 识别逻辑

定义在 `RuleFields.java` 中，用于判断两条规则是否指向同一个 View：

```java
default boolean isSameViewAs(RuleFields other) {
    if (!nullableEquals(getActivityClass(), other.getActivityClass())) return false;
    if (!nullableEquals(getViewClass(), other.getViewClass())) return false;

    if (isRepeatable() && other.isRepeatable()) {
        return Arrays.equals(getItemPath(), other.getItemPath());
    }
    return Arrays.equals(getDepth(), other.getDepth());
}
```

`depth` 和 `itemPath` 是规则在视图树中的坐标，可能因视图树变化而过期。

---

## RulePersistManager 原子写入

### 原子写入流程

```
doPersist(packageName, json)
  │
  ├─ 确保目录 /data/misc/godmode/{package}/ 存在
  ├─ 写入临时文件 {package}.rule.tmp
  ├─ tmpFile.renameTo(ruleFile)  ← 关键：原子重命名
  │   └─ renameTo 失败 → 删除 tmp 并抛异常
  └─ setPermissions(0777)              ← 保证跨进程可读写
```

### 300ms 防抖合并

当大量规则变更在短时间内触发时，只有最后一次变更会被持久化：

```
safePersistRules(packageName, json)
  │
  ├─ synchronized (mPendingWrites):
  │   ├─ 如果已存在待写入队列 → 更新 JSON，调度防抖消息
  │   └─ 否则 → 加入队列，直接执行 doPersist()
  │
  └─ scheduleDebouncedWrite():
      ├─ mHandle.removeMessages(MSG_DEBOUNCE_WRITE, packageName)
      └─ mHandle.sendMessageDelayed(..., 300ms)
```

`mPendingWrites` 使用 `HashMap<String, String>`（曾为 `WeakHashMap`，因弱引用导致防抖队列中包名可能被 GC 回收引发数据丢失，已修复），键为包名，值为最新 JSON。

### HARDWARE 到 ARGB_8888 转换

`HARDWARE` 格式的 Bitmap 不能直接压缩为文件，必须先转换：

```
saveBitmap(bitmap, dir)
  │
  ├─ 如果 bitmap.getConfig() == HARDWARE:
  │   ├─ Bitmap.createBitmap(width, height, ARGB_8888)
  │   └─ Canvas.drawBitmap() 渲染到新 Bitmap
  │
  ├─ 写入 WebP 80% 质量
  └─ 文件名基于 System.currentTimeMillis() 时间戳
```

写入完成后用 `CommonUtils.recycleNullableBitmap()` 回收临时 Bitmap。

### 路径穿越验证

```java
boolean isValidImagePath(String filePath) {
    try {
        return new File(filePath).getCanonicalPath()
                .startsWith(new File(getBaseDir()).getCanonicalPath())
                && filePath.endsWith(IMAGE_FILE_SUFFIX);
    } catch (IOException e) {
        return false;
    }
}
```

双重检查：
1. `getCanonicalPath()` 解析符号链接和 `..` 后以 GodModePro 数据目录为前缀
2. 文件名以 `.webp` 结尾

防止恶意客户端通过 `openImageFileDescriptor()` 读取系统其他目录的文件。

### getAppRuleFilePath 空文件防护（自 `dce8251d`）

`getAppRuleFilePath()` 旧实现中，当规则文件不存在时会调用 `file.createNewFile()` 创建一个空文件。这在规则加载阶段会导致严重问题：`loadRuleData()` 扫描到空 `.rule` 文件时会尝试 Gson 反序列化空内容，空 JSON 被解析为空的规则列表，随后触发 `deleteRules()` 调用 `deleteRuleFile()`，删除该空文件。但更严重的是，如果有其他原因导致规则文件在加载时被当作"空规则"处理，会引发 `deleteRules()` 清空该包的全部磁盘数据。

**修复（`dce8251d`）：**

```java
// 修复前
String getAppRuleFilePath(String packageName) throws IOException {
    File file = new File(getAppDataDir(packageName),
            packageName + RULE_FILE_SUFFIX);
    if (file.exists() || file.createNewFile()) {  // ← 隐患：创建空文件
        FileUtils.setPermissions(file, S_IRWXU | S_IRWXG | S_IRWXO, -1, -1);
        return file.getAbsolutePath();
    }
    throw new FileNotFoundException();
}

// 修复后
String getAppRuleFilePath(String packageName) throws IOException {
    File file = new File(getAppDataDir(packageName),
            packageName + RULE_FILE_SUFFIX);
    if (file.exists()) {  // ← 仅检查，不创建
        return file.getAbsolutePath();
    }
    throw new FileNotFoundException("规则文件不存在: " + file.getAbsolutePath());
}
```

| 旧方案 | 新方案 |
|--------|--------|
| 文件不存在时 `createNewFile()` 创建空文件 | 文件不存在时直接抛 `FileNotFoundException` |
| 空文件触发 `deleteRules()` 清空数据 | 文件不存在跳过加载 |
| 无具体异常信息 | `FileNotFoundException` 附带文件完整路径 |

---

## ObserverRegistry 观察者管理

`ObserverRegistry` 使用 Android 原生 `RemoteCallbackList<ObserverProxy>` 管理跨进程观察者，配合嵌套 `HashMap` 实现**同包名下多观察者**支持。

### 注册表数据结构

```java
// 旧：HashMap<String, IBinder> — 每个包名只能注册一个观察者
// 新：HashMap<String, HashMap<IBinder, ObserverProxy>> — 支持多观察者
private final HashMap<String, HashMap<IBinder, ObserverProxy>> mRegisteredObserverMap;
```

同包名下允许多个独立 `ObserverProxy` 共存（如多个 `SharedViewModel` 实例）。注册时以 `observer.asBinder()` 为键去重，防止同一观察者重复注册。

### ObserverProxy 包装

```java
static final class ObserverProxy implements IObserver {
    final String packageName;  // 包名，用于广播过滤
    final IObserver observer;  // 真实观察者句柄（Binder 代理）
}
```

### 注册与注销

```
addObserver(packageName, observer):
  ├─ computeIfAbsent 创建包名→ObserverProxy 嵌套映射
  ├─ IBinder 去重 — 同一观察者重复注册直接 return
  └─ mRemoteCallbackList.register(proxy)

removeObserver(packageName, observer):
  ├─ 从嵌套映射中精确移除 observer.asBinder() 对应的 proxy
  ├─ 包名下无更多观察者时清理空 HashMap 条目
  └─ mRemoteCallbackList.unregister(proxy)
```

### 包名过滤广播

遍历观察者时，只通知包名匹配的接收方：

```java
void notifyObserverRuleChanged(String packageName, ActRules actRules) {
    forEachLiveObserver((proxy) -> {
        if (TextUtils.equals(proxy.packageName, packageName)
                || TextUtils.equals(proxy.packageName, "*")) {
            proxy.observer.onViewRuleChanged(packageName, actRules);
        }
    });
}
```

`"*"` 包名用于 GodModePro 自身的管理界面（`SharedViewModel`），可接收所有应用的事件。

### 60s 死观察者清理

通过 `pingBinder()` 检查 Binder 代理是否存活，清理时同步更新嵌套映射结构：

```
cleanDeadObservers()  [每 60 秒执行]
  │
  ├─ synchronized (mRemoteCallbackList):
  │   ├─ beginBroadcast()
  │   ├─ 遍历所有 ObserverProxy:
  │   │   └─ pingBinder() == false → unregister() 移除
  │   └─ finishBroadcast()
  │
  └─ 同步更新 mRegisteredObserverMap:
      ├─ 从嵌套 HashMap 中移除死亡 proxy
      └─ 包名下无更多观察者时清理空条目
```

---

## RuleServiceClient 懒加载 + Binder 重连

Client 端的服务代理，采用 DCL 懒加载 + `ensureService()` 按需重连机制。

### 新架构：懒加载 + 自动重连 + 短退避重试（自 `e8e72a6`）

```
getDefault()  [DCL 双检锁单例]
  └─ new RuleServiceClient()
       └─ ensureService()  ← 首次调用时获取 Service
            │
            ├─ 快速路径: mBinder != null && isBinderAlive() → 直接返回
            │
            └─ 慢速路径: 同步块内重新获取:
                 ├─ connectWithRetry()  ← 短退避重试（最多 3 次）
                 │   ├─ XServiceManager.pingBridge()  ← 探测桥接存活
                 │   ├─ XServiceManager.getService("godmode")
                 │   └─ 失败 → sleep 80ms/160ms → 重试
                 ├─ null → 返回 FALLBACK + 记录 mLastError
                 ├─ service.linkToDeath(callback)  ← 死亡通知自动清状态
                 │   └─ 死亡时: mLastError = "godmode 服务 Binder 已死亡，等待下次重连"
                 └─ mBinder = service, mGMM = Stub.asInterface(service)
```

核心改进：

| 旧方案 | 新方案 |
|--------|--------|
| 构造函数内一次性获取 Service | `ensureService()` 每次调用前检查 Binder 存活状态 |
| 服务死亡后永久不可用 | `linkToDeath` 监听死亡，自动标记 `mBinder=null`，下次调用自动重连 |
| 直接调用 `getService` 无重试 | `connectWithRetry()` 短退避重试（80ms/160ms），先 ping 探测桥接 |
| 失败时无用户可读信息 | `getLastError()` + `buildBridgeError()` 提供精确失败原因 |
| `IGodModeManager.Default` 内联创建 | 静态常量 `FALLBACK` 复用，避免临时对象 |
| 无 `logError` 死亡检测 | `DeadObjectException` 或 `pingBinder()` 失败时调用 `markServiceDead()` |
| 无 `removeObserver()` | 新增 `removeObserver()` 方法，支持 ViewModel 生命周期取消注册 |

### 实现要点

```java
private IGodModeManager ensureService() {
    // 1. 快速路径（无锁）
    if (mBinder != null && mBinder.isBinderAlive()) return mGMM;

    // 2. 慢速路径（加锁）
    synchronized (this) {
        if (mBinder != null && mBinder.isBinderAlive()) return mGMM;

        // 自 e8e72a6：connectWithRetry 取代直接 getService
        IBinder service = connectWithRetry();
        if (service == null) {
            mBinder = null; mGMM = null;
            mLastError = buildBridgeError();
            return FALLBACK;
        }

        // 3. 注册 Binder 死亡监听
        service.linkToDeath(() -> {
            synchronized (this) {
                if (mBinder == service) {
                    mBinder = null; mGMM = null;
                    mLastError = "godmode 服务 Binder 已死亡，等待下次重连";
                }
            }
        }, 0);

        mBinder = service;
        mGMM = IGodModeManager.Stub.asInterface(service);
        mLastError = null;
        return mGMM;
    }
}
```

### 连接重试机制（自 `e8e72a6`）

`connectWithRetry()` 在获取服务前先探测桥接并短退避重试：

```java
private IBinder connectWithRetry() {
    for (int i = 0; i < 3; i++) {
        if (!XServiceManager.pingBridge()) {
            mLastError = buildBridgeError();
        } else {
            IBinder service = XServiceManager.getService("godmode");
            if (service != null) return service;
            mLastError = buildBridgeError();
        }
        if (i < 2) sleepQuietly(i == 0 ? 80L : 160L);
    }
    return null;
}
```

| 参数 | 值 | 说明 |
|------|-----|------|
| 最大重试次数 | 3 | 前两次失败后分别等待 80ms / 160ms |
| ping 前置探测 | `pingBridge()` | 在 `getService` 前先确认桥接存活 |
| 失败处理 | `buildBridgeError()` | 每次失败记录诊断信息 |

### 桥接错误诊断（自 `e8e72a6`）

`buildBridgeError()` 根据 `XServiceManager.pingBridge()`、`getRemoteBridgeStatus()` 和 `getLastError()` 的返回信息生成人类可读的错误原因：

| 检测条件 | 返回信息 |
|----------|---------|
| `bridgeInstalled == false` | "XServiceManager 桥接未安装，请确认模块已在 LSPosed 的 android 作用域启用并重启系统。" |
| `systemServer == false` | "XServiceManager 桥接没有运行在 system_server，当前注入进程异常。" |
| `registeredServiceCount == 0` | "XServiceManager 桥接已安装，但 godmode 服务尚未注册。" |
| `lastError` 非空 | 拼接桥接内部错误信息 |
| clipboard 不可访问 | "系统 clipboard 服务不可访问，XServiceManager 无法建立桥接。" |
| 私有事务未被处理 | "XServiceManager 私有事务未被 clipboard 桥接处理，请确认模块已启用并重启系统。" |
| godmode 未注册 | "XServiceManager 桥接已连接，但 godmode 服务未注册。" |
| 兜底 | "XServiceManager 桥接不可用，可能是模块未在 android 作用域启用或 system_server 尚未完成注入。" |

### getLastError()（自 `e8e72a6`）

暴露最近一次失败原因给 UI 层，用于在"未启用模块"弹窗中显示精确的诊断信息：

```java
public String getLastError() {
    String error = mLastError;
    if (error == null || error.trim().isEmpty()) {
        error = XServiceManager.getLastError();
    }
    return error;
}
```

`GeneralPreferenceFragment.showEnableModuleDialog()` 调用 `client.getLastError()` 获取错误信息，并显示 `not_active_module_with_reason` 字符串资源。

### logError 增强

### logError 增强（自 `e8e72a6`）

```java
private void logError(String method, RemoteException e) {
    if (e instanceof DeadObjectException
            || mBinder == null || !mBinder.isBinderAlive()) {
        markServiceDead();
    }
    mLastError = "RuleServiceClient#" + method + " 调用失败: " + e.getMessage();
    Logger.e(TAG, "RuleServiceClient#" + method + " failed: " + e.getMessage());
}
```

失败时同步记录 `mLastError`，使 UI 层的错误提示更加精确。

### 新增：removeObserver

`SharedViewModel.onCleared()` 中调用 `removeObserver()` 取消注册，配合 `ObserverRegistry` 多观察者支持，防止 ViewModel 重建导致的 observer 泄漏：

```java
// SharedViewModel
private final IObserver mRuleObserver = new IObserver.Stub() { ... };

@Override
protected void onCleared() {
    super.onCleared();
    RuleServiceClient.getDefault().removeObserver("*", mRuleObserver);
    // ...
}
```

### Runtime 异常兜底

`getAllRules()` / `getRules()` 保留 `catch (RuntimeException)` 兜底，当服务端反序列化旧格式 Parcel 失败时（如 `BadParcelableException`），静默返回空集合而非崩溃。此兜底现为通用安全网，不再关联特定类名迁移。

---

## PermissionEnforcer

验证 IPC 调用方的身份，防止未授权的 App 访问 GodModePro 的规则数据。

### 校验原理

```java
boolean checkPermission(String permPackage) {
    int callingUid = Binder.getCallingUid();              // 获取调用方 UID
    String[] packagesForUid = mContext.getPackageManager() // UID → 包名映射
            .getPackagesForUid(callingUid);
    return packagesForUid != null && Arrays.asList(packagesForUid).contains(permPackage);
}
```

`Binder.getCallingUid()` 获取的是 IPC 调用发起方的 UID，而非服务进程自身的 UID，确保调用方身份无法伪造。

### 双模式校验

| 模式 | 方法 | 用途 | 校验目标 |
|------|------|------|----------|
| 单包名 | `enforcePermission(String message)` | 管理员操作 | 仅允许 GodModePro 自身包名 (`com.viewblocker.jrsen`) |
| 多包名 | `enforcePermission(String[] permPackages, String message)` | 应用规则操作 | 允许目标 App 或 GodModePro 自身 |
| 无校验 | 无 `enforcePermission` 调用 | 工具栏偏好 | 允许任意进程读写，工具栏偏好不含敏感数据 |

---

## ServiceObserver 主线程桥接

`ServiceObserver` 实现 `IObserver.Stub`，将 Binder 线程回调桥接到主线程。重构后不再直接调用 `HookLauncher`，而是通过 `Callback` 接口委托给 `AppInjector`，实现依赖解耦。

```java
public final class ServiceObserver extends IObserver.Stub implements Handler.Callback {

    public interface Callback {
        void onEditModeChanged(boolean enable);
        void onViewRulesChanged(ActRules actRules);
    }

    private final Handler mHandler = new Handler(Looper.getMainLooper(), this);
    private final Callback mCallback;

    public ServiceObserver(Callback callback) {
        mCallback = callback;
    }

    @Override
    public void onViewRuleChanged(String packageName, ActRules actRules) {
        mHandler.obtainMessage(ACTION_VIEW_RULES_CHANGED, actRules).sendToTarget();
    }

    @Override
    public boolean handleMessage(Message msg) {
        if (msg.what == ACTION_EDIT_MODE_CHANGED) {
            mCallback.onEditModeChanged((Boolean) msg.obj);
        } else if (msg.what == ACTION_VIEW_RULES_CHANGED) {
            mCallback.onViewRulesChanged((ActRules) msg.obj);
        }
        return true;
    }
}
```

`IObserver.Stub` 在 Binder 线程池中接收回调，`Handler(Looper.getMainLooper())` 确保主线程执行。`Callback` 接口由 `AppInjector` 注入具体实现，取代了原先对 `HookLauncher` 的静态依赖，便于测试替换和跨模块复用。

---

## ModuleLifecycle 状态机

`ModuleLifecycle`（`com.kaisar.xposed.godmode.control`）管理 GodModePro 模块在系统服务中的生命周期状态。定义以下状态转换：

| 状态 | 说明 |
|------|------|
| `UNINITIALIZED` | 初始态，服务尚未启动 |
| `STARTING` | 服务正在初始化 |
| `RUNNING` | 正常运行，IPC 可接受请求 |
| `SHUTTING_DOWN` | 正在释放资源 |
| `TERMINATED` | 已终止 |

状态机确保在服务启动/关闭期间，`RuleServiceServer` 不会在未就绪时处理 IPC 请求。

## RuleManager Binder 主通道

`RuleManager`（`com.kaisar.xposed.godmode.runtime`）是运行时模块侧的规则访问入口。它封装了 Binder IPC 主通道调用，并在 IPC 不可用时提供**文件快照兜底**——直接读取磁盘上的 `.rule` 文件作为降级数据源，确保 UI 层在桥接未就绪时仍能展示历史规则。

---

## 文件存储结构

```
/data/misc/godmode/
├── toolbar_prefs.json                     # 工具栏偏好（JSON）
├── godmodepro.log                          # 统一日志文件（所有进程，含 system_server）
├── godmodepro.log.1                        # 日志轮转（2MB × 3 份）
├── godmodepro.log.2
├── godmodepro.log.3
├── com.example.app/                       # 目标应用包名目录
│   ├── com.example.app.rule              # JSON 规则文件
│   ├── 1712345678.webp                   # 屏蔽快照截图 (WebP 80%)
│   ├── 1712345679.webp                   # 修改替换图片
│   └── ...
├── com.kaisar.xposed.godmode/            # GodModePro UI 自身
│   ├── ...                               
│   └── ...
└── ...
```

### 规则文件格式

规则以 JSON 格式存储在 `.rule` 文件中，每条 `RuleRecord` 包含 40 个字段，涵盖：

- **规则标识**: `ruleTag`, `label`, `packageName`, `versionCode`
- **视图坐标**: `depth[]`, `itemPath[]`, `activityClass`, `viewClass`
- **匹配配置**: `matchMode`, `viewType`（信息流 itemViewType 过滤，旧名 matchThreshold）
- **修改参数**: `modWidth`, `modHeight`, `modAlpha`, `modText` 等
- **图片引用**: `imagePath` 指向 `.webp` 文件

### 数据加载流程

```
RuleServiceServer 构造时:
  └─ WorkflowOrchestrator 构造 → sendEmptyMessage(LOAD_RULES)
       └─ RulePersistManager.loadRuleData()
            ├─ 扫描 /data/misc/godmode/ 目录
            ├─ 读取每个子目录下的 .rule 文件
            ├─ Gson 反序列化为 ActRules
            ├─ 清理空规则列表和空目录
            └─ 放入 RuleCacheManager 缓存
```

---

## 孤儿图片清理

每 120 秒自动执行一次 `cleanAllOrphanImages()`，防止磁盘上堆积未被引用的图片文件。

```
cleanAllOrphanImages():
  │
  ├─ 扫描 /data/misc/godmode/{pkg}/ 下的所有 .webp 文件
  ├─ 对比 RuleCacheManager 缓存中引用的图片路径集合
  └─ 删除磁盘上存在但未被任何规则引用的 .webp 文件
```

### 防重复调度

```java
// mOrphanCleanPending 布尔标记防止重复调度
if (!mOrphanCleanPending) {
    mOrphanCleanPending = true;
    mHandle.sendEmptyMessageDelayed(CLEAN_ORPHANS, 120_000);
}
```

每次规则变更后延迟 2 分钟触发，清理完成后重置标记。

---

## 关键类索引

| 类名 | 角色 | 所在模块 |
|------|------|----------|
| `RuleServiceServer` | AIDL Stub 实现，服务端中央控制器 | control |
| `RuleServiceClient` | DCL 单例，客户端代理 | ipc |
| `WorkflowOrchestrator` | Handler 异步编排调度 | control |
| `RuleCacheManager` | synchronized 内存缓存 | control |
| `RulePersistManager` | 原子写入 + JSON/Bitmap 持久化 | control |
| `ObserverRegistry` | RemoteCallbackList 跨进程观察者 | control |
| `PermissionEnforcer` | UID 校验 | control |
| `ServiceObserver` | 主线程桥接 | ipc |
| `SharedViewModel` | IPC 观察者注册/注销 + 规则数据驱动 UI | app |
| `IGodModeManager` | AIDL 服务接口 (15 方法) | app/aidl |
| `IObserver` | AIDL 回调接口 (2 方法) | app/aidl |
| `XServiceManager` | 系统服务注入框架 | libxservicemanager |
| `RuleRecord` | Parcelable + Gson 规则数据 (40 字段) | app |
| `Logger` | 日志工具类 | engine |
| `ModuleLifecycle` | 模块状态机，管理启动/运行/终止状态 | control |
| `RuleManager` | Binder 主通道 + 文件快照兜底 | runtime |
