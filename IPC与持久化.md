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
 │  │  │PermissionEnforcer│  │            RuleRepository               │  │  │
 │  │  │(UID→包名校验)     │  │  (HandlerThread "rule-repository")      │  │  │
 │  │  └──────────────────┘  │  ┌─────────────────┐ ┌────────────────┐  │  │  │
 │  │                        │  │   RuleCache     │ │   RuleStore    │  │  │  │
 │  │                        │  │  (内存缓存)       │ │  (原子写入)     │  │  │  │
 │  │                        │  ├─────────────────┤ └────────────────┘  │  │  │
 │  │                        │  │ObserverRegistry │                      │  │  │
 │  │                        │  │(RemoteCallback) │                      │  │  │
 │  │                        │  └─────────────────┘                      │  │  │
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

### IGodModeManager (服务端接口，16 个方法)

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

    // ── 日志转发 ──
    void log(int level, String packageName, long timestamp, String tag, String msg);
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
    mPermissionEnforcer = new PermissionEnforcer(context);
    mControlThread = new HandlerThread("control-handler");
    mControlThread.start();
    mControlHandler = new Handler(mControlThread.getLooper(), this::handleControlMessage);
    mObserverRegistry = new ObserverRegistry(..., mControlHandler, MSG_CLEAN_OBSERVERS);
    mRepository = new RuleRepository(mGson, Logger.getLogger("RuleRepository"),
        mObserverRegistry);
    Logger.setWriter((level, tag, msg, timestamp) -> {
        GodModeLog.write(level, "system_server", tag, msg, timestamp);
    });  // system_server 启用日志写入统一文件 godmodepro.log
    mRepository.loadAll(...);
    mStarted = true;
    mLogger.i("GMMService started, loading rules from /data/misc/godmode");
}
```

### AIDL 方法实现模式

每个 AIDL 方法在入口处调用 `mPermissionEnforcer.enforcePermission()` 进行权限校验，然后：

- **写操作** → 委托给 `mRepository`，在 `rule-repository` 线程内更新 `RuleCache` 并通过 `RuleStore` 异步落盘
- **查询操作** → 直接从 `mRepository` 的 `RuleCache` 读取缓存

```
┌─ AIDL 方法入口
│
├─ enforcePermission()  ← 权限校验（Binder 调用线程）
│   └─ 通过 ──▶ 业务逻辑
│   └─ 拒绝 ──▶ 抛 RemoteException
│
├─ 写操作 (writeRule / deleteRule 等)
│   └─ mRepository.handleXxx()  ← 异步到 rule-repository
│
└─ 查询操作 (getRules / getAllRules 等)
    └─ mRepository.getXxx()  ← 直接读缓存
```

---

## RuleRepository 规则仓库

`RuleRepository` 是整个服务端的核心仓储，整合了内存缓存、磁盘持久化和观察者通知三大职责。通过 `HandlerThread("rule-repository")` 执行文件 I/O 和异步写入，配合 `RuleCache` 的读写锁保护同步读写。内部包含 `RuleCache`（内存缓存）和 `RuleStore`（磁盘读写）两个内嵌组件。

### RuleCache 内存缓存

`RuleCache` 使用 `ReentrantReadWriteLock` 进行细粒度读写分离锁定（读锁：`getAllRules/getRules/size`；写锁：`applyRule/deleteAll`），提供高并发安全的内存规则缓存。

#### 规则替换合并策略

当 `RuleCache.apply()` 找到已存在的规则时（`isSameViewAs()` 匹配），不再直接覆盖替换。如果新规则中 `alias` 为 null 而旧规则中存在，保留旧值的 `alias` 字段，防止因某些路径（如 AIDL 传输）未携带辅助字段导致数据丢失。

#### 防御性拷贝

所有查询方法返回深拷贝而非内部引用，避免调用方通过返回值修改缓存。

#### isSameViewAs 识别逻辑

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

### RuleStore 原子写入

#### 原子写入流程

```
persistNow(packageName, json)
  │
  ├─ 确保目录 /data/misc/godmode/{package}/ 存在
  ├─ 写入临时文件 {package}.rule.tmp
  ├─ tmpFile.renameTo(ruleFile)  ← 关键：原子重命名
  │   └─ renameTo 失败 → 删除 tmp 并抛异常
  └─ setPermissions(0777)              ← 保证跨进程可读写
```

#### 300ms 防抖合并

当大量规则变更在短时间内触发时，只有最后一次变更会被持久化：

```
persistAsync(packageName, json, generation)
  │
  ├─ synchronized (mPendingWrites):
  │   ├─ 如果 package 已被更高 generation 的 delete-all 覆盖 → 跳过
  │   └─ 保存 PendingWrite(json, generation)
  │
  ├─ mHandle.removeMessages(MSG_DEBOUNCE_WRITE, packageName)
  └─ mHandle.sendMessageDelayed(..., 300ms)
```

`RuleCache` 为每次写入/删除分配单调递增的 `generation`。`deleteRules(packageName)` 会立即调用 `RuleStore.cancelPendingWrite(packageName, generation)` 登记删除代际并移除防抖写入；旧的 snapshot 写入即使已经进入工作线程，也会在保存图片后再次检查 generation，若已被 delete-all 覆盖则删除刚生成的图片并放弃写回缓存。

#### HARDWARE 到 ARGB_8888 转换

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

#### 路径穿越验证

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

#### 空文件防护

`getAppRuleFilePath()` 旧实现中，当规则文件不存在时会调用 `file.createNewFile()` 创建一个空文件。这在规则加载阶段会导致严重问题。当前实现在文件不存在时直接抛 `FileNotFoundException`。

### 规则写入流程

```
handleWrite(WriteMessage)
  │
  ├─ 1. 查询缓存中旧 imagePath（只读）
  ├─ 2. I/O: 保存新 Bitmap 为 .webp ← 失败则 return（缓存未修改，无需回滚）
  ├─ 3. 再次检查 delete-all generation，过期则删除新图并 return
  ├─ 4. 成功 → 更新缓存（apply，含新 imagePath，沿用同一 generation）
  ├─ 5. 通知观察者 + persistAsync() 持久化 JSON
  ├─ 6. 删除旧图片文件
  └─ 7. scheduleOrphanCleanup() 调度孤儿清理
```

**设计要点**：

- I/O（saveBitmap）先于缓存更新。如果 saveBitmap 失败，缓存未被修改，无需回滚
- snapshot 分支先保存图片再更新缓存；delete-all 分支用 generation 阻断 stale write，避免旧写入在删除后把规则加回缓存
- 规则删除以缓存中实际移除的 RuleRecord 为准，同时清理 `imagePath` 和 `modImagePath`
- 文件 I/O 在 `rule-repository` 线程上执行，不阻塞 AIDL Binder 线程
- 旧链式消息架构已合并为单 handler 执行，消除了异步链断裂风险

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

### 新架构：懒加载 + 自动重连 + 线程感知短退避重试

```
getDefault()  [DCL 双检锁单例]
  └─ new RuleServiceClient()
       └─ ensureService()  ← 首次调用时获取 Service
            │
            ├─ 快速路径: mBinder != null && isBinderAlive() → 直接返回
            │
            └─ 慢速路径: 同步块内重新获取:
                 ├─ connectWithRetry()  ← 后台短退避重试；主线程只快速探测 1 次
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
| 直接调用 `getService` 无重试 | `connectWithRetry()` 后台短退避重试（80ms/160ms），主线程只探测一次避免 UI 卡顿 |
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

        // connectWithRetry 取代直接 getService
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

### 连接重试机制

`connectWithRetry()` 在获取服务前先探测桥接。后台线程最多 3 次，主线程只执行 1 次快速探测，避免 `Thread.sleep(80/160ms)` 阻塞 UI：

```java
private IBinder connectWithRetry() {
    int retryCount = isMainThread() ? 1 : CONNECT_RETRY_COUNT;
    for (int i = 0; i < retryCount; i++) {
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
| 最大重试次数 | 后台 3 次 / 主线程 1 次 | 后台前两次失败后分别等待 80ms / 160ms，主线程不等待 |
| ping 前置探测 | `pingBridge()` | 在 `getService` 前先确认桥接存活 |
| 失败处理 | `buildBridgeError()` | 每次失败记录诊断信息 |

### 桥接错误诊断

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

### getLastError()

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

```java
private void logError(String method, RemoteException e) {
    if (e instanceof DeadObjectException
            || mBinder == null || !mBinder.isBinderAlive()) {
        markServiceDead();
    }
    mLastError = "RuleServiceClient#" + method + " 调用失败: " + e.getMessage();
    Logger.logcatE(TAG, "RuleServiceClient#" + method + " failed: " + e.getMessage());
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
    return containsPackage(getCallingPackages(), permPackage);
}

String[] getCallingPackages() {
    int callingUid = Binder.getCallingUid();              // 获取调用方 UID
    return mContext.getPackageManager().getPackagesForUid(callingUid);
}
```

`Binder.getCallingUid()` 获取的是 IPC 调用发起方的 UID，而非服务进程自身的 UID，确保调用方身份无法伪造。

### 双模式校验

| 模式 | 方法 | 用途 | 校验目标 |
|------|------|------|----------|
| 单包名 | `enforcePermission(String message)` | 管理员操作 | 仅允许 GodModePro 自身包名 (`com.viewblocker.jrsen`) |
| 多包名 | `enforcePermission(String[] permPackages, String message)` | 应用规则操作 | 允许目标 App 或 GodModePro 自身 |
| 条件读 | `getToolbarHiddenItems()` | 工具栏偏好读取 | GodModePro 自身，或调用 UID 下任一包已注册观察者 |
| 单包名写 | `setToolbarHiddenItems()` | 工具栏偏好写入 | 仅允许 GodModePro 自身 |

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

## ModuleLifecycle 分层健康状态机

`ModuleLifecycle`（`com.kaisar.xposed.godmode.control`）管理 GodModePro 模块的整体健康状态，通过分层健康标签追踪各个子系统的状态。

### 状态定义

| 状态 | 说明 |
|------|------|
| `INIT` | 初始态，模块尚未加载 |
| `LOADING` | 加载中，各层正在初始化 |
| `READY` | 正常运行，所有 requiredLayers 全部 HEALTHY |
| `DEGRADED` | 降级运行，部分层为 DEGRADED 但无 ERROR |
| `ERROR` | 错误态，至少一层为 ERROR |

### 分层健康标签（Layer）

| 标签 | 说明 |
|------|------|
| `CONTROL` | 控制层健康 |
| `DATA` | 数据层健康 |
| `INJECTION` | 注入层健康 |
| `RUNTIME` | 运行时健康 |

### 健康枚举（Health）

| 状态 | 说明 |
|------|------|
| `HEALTHY` | 健康 |
| `DEGRADED` | 降级 |
| `ERROR` | 错误 |
| `UNKNOWN` | 初始未知 |

### 状态转换规则

```
INIT → (外部调用 transition(LOADING)) → LOADING → (allHealthy) → READY
                                                    ↓ (anyDegraded 且 state != INIT)
                                                    DEGRADED
                                                    ↓ (anyError，来自任何非 INIT 状态)
                                                    ERROR
ERROR ← (anyError，可从任何状态直接进入)
DEGRADED ← (anyDegraded 且 state != INIT，可从 LOADING/READY 进入)
```

**约束：**
- `READY` 仅在 `LOADING` 状态下且全部 `requiredLayers` HEALTHY 时达到
- `DEGRADED→READY` 的自动回迁不存在，要求外部手动 `transition(LOADING)` 后重新评估
- `ERROR` 具有最高优先级，覆盖其他所有状态

### API

| 方法 | 说明 |
|------|------|
| `transition(State)` | 直接转换到指定状态 |
| `markHealthy(Layer)` | 标记指定层为健康，触发 `recomputeOverall()` |
| `markDegraded(Layer, reason)` | 标记指定层为降级 |
| `markError(Layer, reason)` | 标记指定层为错误 |
| `isOperational()` | 检查是否可工作（READY 或 DEGRADED） |
| `getDiagnostics()` | 获取诊断信息快照 |

状态机在 `RuleServiceServer` 构造时创建，数据加载完成后调用 `markHealthy(Layer)` 更新各层健康状态。

## RuleManager Binder 主通道

`RuleManager`（`com.kaisar.xposed.godmode.orchestrator`）是运行时模块侧的规则访问入口。它通过 Binder 从 system_server 的 `RuleRepository` 获取规则缓存，是规则获取的单一主通道。

---

## 文件存储结构

```
/data/misc/godmode/
├── toolbar_prefs.json                     # 工具栏偏好（JSON）
├── godmodepro.log                          # 统一日志文件（所有进程，含 system_server）
├── godmodepro.log.bak                      # 日志轮转备份（≥ 2MB 时重命名）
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
  └─ RuleRepository.loadAll()
       └─ RuleStore.loadAllRules()
            ├─ 扫描 /data/misc/godmode/ 目录
            ├─ 读取每个子目录下的 .rule 文件
            ├─ Gson 反序列化为 ActRules
            ├─ 清理空规则列表和空目录
            └─ 放入 RuleCache 缓存
```

---

## 备份与恢复

`RuleBackupManager` 位于 `backup/` 包，负责把规则 manifest、主截图和修改图片打包为 `.gzip`，或从备份中恢复并通过 IPC 写回 system_server。

### 备份流程

```
backupRules(toUri, packageName, rules)
  ├─ 为每条规则 clone 一份副本
  ├─ 通过 RuleServiceClient.openImageFileDescriptor() 读取 imagePath
  ├─ 修改图 modImagePath 与主图不同则额外复制为 mod_*.webp
  ├─ manifest.json 中只保留备份包内的相对文件名
  └─ ZipUtils.compress() 输出到用户选择的 Uri
```

### 恢复流程

```
restoreRules(fromUri)
  ├─ ZipUtils.uncompress() 解压到 app cache/restore
  │    └─ 对每个 ZipEntry 做 canonical path 校验，防 Zip Slip
  ├─ 读取 manifest.json 并逐条反序列化 RuleRecord
  ├─ resolveRestoredFile() 再次校验 imagePath / modImagePath 位于恢复目录内
  ├─ modImagePath 存在时先 saveImageFile()，把新路径写回规则
  └─ writeRule(packageName, rule, snapshot) 一次写入完整规则
```

主图不再由恢复流程单独调用 `saveImageFile()`，而是交给 `writeRule(snapshot)` 在服务端保存，避免同一张主图被保存两次并留下孤儿文件。修改图需要先保存并写回 `modImagePath`，随后与主图路径一起进入同一次 `writeRule()`，避免异步写入导致规则短暂缺少修改图。

---

## 孤儿图片清理

每 120 秒自动执行一次 `cleanAllOrphanImages()`，防止磁盘上堆积未被引用的图片文件。

```
cleanAllOrphanImages():
  │
  ├─ 扫描 /data/misc/godmode/{pkg}/ 下的所有 .webp 文件
  ├─ 对比 RuleCache 缓存中引用的图片路径集合
  └─ 删除磁盘上存在但未被任何规则引用的 .webp 文件
```

### 防重复调度

```java
if (!mHandle.hasMessages(MSG_CLEAN_ORPHANS)) {
    mHandle.sendEmptyMessageDelayed(MSG_CLEAN_ORPHANS, 120_000);
}
```

每次规则变更后延迟 2 分钟触发，`Handler` 消息队列保证同一时间只有一个清理任务待执行。

---

## 关键类索引

| 类名 | 角色 | 所在模块 |
|------|------|----------|
| `RuleServiceServer` | AIDL Stub 实现，服务端中央控制器 | control |
| `RuleServiceClient` | DCL 单例，客户端代理 | ipc |
| `RuleRepository` | 规则仓库，整合 RuleCache（内存缓存）+ RuleStore（原子写入）+ ObserverRegistry | control |
| `ObserverRegistry` | RemoteCallbackList 跨进程观察者 | control |
| `PermissionEnforcer` | UID 校验 | control |
| `ServiceObserver` | 主线程桥接 | ipc |
| `SharedViewModel` | IPC 观察者注册/注销 + 规则数据驱动 UI | app |
| `IGodModeManager` | AIDL 服务接口 (16 方法，含日志转发 `log(...)`) | app/aidl |
| `IObserver` | AIDL 回调接口 (2 方法) | app/aidl |
| `XServiceManager` | 系统服务注入框架 | libxservicemanager |
| `RuleRecord` | Parcelable + Gson 规则数据 (40 字段) | app |
| `Logger` | 日志工具类 | engine |
| `ModuleLifecycle` | 模块状态机，管理启动/运行/终止状态 | control |
| `RuleManager` | Binder 主通道，规则运行时访问入口 | orchestrator |
| `RuleBackupManager` | 规则 ZIP 备份/恢复，校验恢复图片路径并通过 IPC 写回规则 | backup |
