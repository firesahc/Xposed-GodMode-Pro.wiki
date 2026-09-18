# IPC 与持久化

> **版本与权威性：** 本页反映当前开发主线 **post-6.11.0** 的唯一跨进程合同。规范性设计以主仓库 [`docs/6.10-ipc-authority.md`](https://github.com/firesahc/Xposed-GodMode-Pro/blob/main/docs/6.10-ipc-authority.md) 与 [`docs/adr/0002-6-10-ipc-authority.md`](https://github.com/firesahc/Xposed-GodMode-Pro/blob/main/docs/adr/0002-6-10-ipc-authority.md) 为准。旧 `IGodModeManager`/`IObserver`/`AssetWriteSession`/`openAssetWrite()` 已删除，不提供双协议 fallback；`RuleRecord` JSON/Parcelable/ZIP V1 不变。6.11.0 之后客户端旧 `RuleServiceClient` 已删除，原职责拆分为七个门面（`ServiceConnection/LogBridge/RuleReader/ObserverCenter/LeaseHub/RuleEditorClient/ImageStore`）。

v6.10 保持 v6.9 的规则数据面不动，只收敛"谁能写、如何通知、如何判定服务可信"。`system_server` 内的 `RuleRepository` 是唯一写入权威，客户端只通过七个门面持有的 `IRuleService` 间接访问它（建连 `ServiceConnection`、日志 `LogBridge`、快照读 `RuleReader`、观察者 `ObserverCenter`、租约 `LeaseHub`、编辑写入 `RuleEditorClient`、图片 `ImageStore`）。

---

## IPC 整体架构（v6.10 单一合同）

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        目标 App / 管理端进程 (Client)                        │
│              （旧 RuleServiceClient 已删除，下为七门面分工）                  │
│  ┌───────────────┐   ┌──────────────────────┐   ┌──────────────────┐     │
│  │ ViewController│   │  ServiceConnection   │   │  IRuleService    │     │
│  │ (编排)        │◄──│  (DCL 单例, 建连)    │──▶│  (Stub.asInterface)│    │
│  └───────┬───────┘   └──────────┬───────────┘   └─────────┬────────┘     │
│          │               ▲      │  descriptor + identity   │              │
│          │               │      │  SharedMemory 快照        │ Binder IPC   │
│          │               │      │  pipe FD mutate           │ (clipboard)  │
│  ┌───────────────┐       │      │                           │              │
│  │ServiceObserver│───────┘      │  IRuleObserver (edit+rules)              │
│  │(implements    │  ┌──────────┴──────────┐                 │              │
│  │ObserverCenter │  │RuleReader(快照)/     │                 │              │
│  │.ObserverCall- │  │ObserverCenter(观察+  │                 │              │
│  │back, 主线程桥接)│ │编辑投影)/LeaseHub    │                 │              │
│  └───────────────┘  │(租约)/LogBridge(日志) │                 │              │
│                     │/RuleEditorClient(编辑 │                 │              │
│                     │写入, editor包)/       │                 │              │
│                     │ImageStore(图片)       │                 │              │
│                     └─────────────────────┘                 │              │
└───────────────────────────────────────────────────────────┼──────────────┘
                                                            │
┌───────────────────────────────────────────────────────────┼──────────────┐
│                 SystemServer 进程 (Server)                 │             │
│                                                           ▼              │
│  ┌────────────────────────────────────────────────────────────────────┐  │
│  │                   RuleServiceServer (IRuleService.Stub)            │  │
│  │  getServiceIdentity() → ServiceIdentityParcel{protocol,build,fingerprint}│
│  │  openOperation/closeOperation → OperationLeaseController            │  │
│  │  mutate(RuleMutationRequest{ruleJson+2×FD}) → IncomingImageReader  │  │
│  │  undoLatest(UndoRequest) / getUndoState() → EditorHistoryOwnerRegistry│
│  │  getAllRulesSnapshot/getRulesSnapshot → RuleSnapshotParcel{SharedMemory}│
│  │  addObserver/removeObserver → ObserverRegistry(IRuleObserver)      │  │
│  └────────────────────────────────┬───────────────────────────────────┘  │
│                                   │                                      │
│  ┌────────────────────────────────▼───────────────────────────────────┐  │
│  │                        RuleRepository                               │  │
│  │   RuleCache (RWLock + generation)  +  RuleStore (原子 rename)        │  │
│  │   AuthoritativeUndoJournal (容量10, lineage)  +  ObserverRegistry    │  │
│  │   └─ persist-first: candidate 先落盘成功才 commit + notify          │  │
│  └────────────────────────────────┬───────────────────────────────────┘  │
│                                   │                                      │
│  ┌────────────────────────────────▼───────────────────────────────────┐  │
│  │  磁盘 /data/misc/godmode/                                         │  │
│  │  com.example.app/                                                  │  │
│  │  ├── com.example.app.rule          # JSON (扁平, 含 imagePath)      │  │
│  │  ├── 1712345678.webp               # 主图 (WebP)                    │  │
│  │  ├── 1712345679.webp               # 修改图                         │  │
│  │  └── .incoming-* (临时, finally 清理)                              │  │
│  │  toolbar_prefs.json / godmodepro.log(+.bak)                        │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 唯一合同指纹与握手

### RuleServiceContract

```java
// app/src/main/java/com/kaisar/xposed/godmode/ipc/RuleServiceContract.java
public final class RuleServiceContract {
    public static final String SERVICE_NAME = "godmode";
    public static final String DESCRIPTOR = "com.kaisar.xposed.godmode.ipc.contract.IRuleService";
    public static final int PROTOCOL_VERSION = 61000;
    public static final int BUILD_VERSION_CODE = BuildConfig.VERSION_CODE; // 随构建单调递增
    public static final String CONTRACT_FINGERPRINT = "iruleservice-61000-fd-mutate-v3";
    public static final String GLOBAL_SCOPE = "*"; // 管理端/空快照域
    // service state: STARTING/READY/REBOOT_REQUIRED/FAILED
    // snapshot: READY/EMPTY/UNAVAILABLE
    // operation: OP_EDIT/OP_RESTORE/OP_MUTATION/OP_BACKUP
    // mutation: WRITE/UPDATE/DELETE/DELETE_ALL/SET_TOOLBAR
    // result: 12 态（6.11 起语义分类收纳为静态 helpers：
    //   isTerminalSuccess/isRetryableTransient/isUncertain，消费侧禁止手写裸比较）
}
```

### IRuleService 核心面

`app/src/main/java/com/kaisar/xposed/godmode/ipc/contract/IRuleService.aidl` 定义（system_server 与客户端同源）：

- `ServiceIdentityParcel getServiceIdentity()` — transaction 1，含 `protocolVersion/buildVersionCode/contractFingerprint/serviceState`
- `RuleSnapshotParcel getAllRulesSnapshot()` / `getRulesSnapshot(String packageName)` — 返回只读 `SharedMemory` + `generation/length/sha256`
- `OperationLeaseParcel openOperation(int type, String packageName, ILeaseOwner owner)` / `closeOperation(String token, ILeaseOwner owner)` — 短租约
- `RuleMutationResult mutate(RuleMutationRequest request, ILeaseOwner owner)` — 单次 FD 写入（含 `ruleJson + mainFd + modifiedFd + captureUndo`）
- `UndoStateParcel getUndoState(String packageName, ILeaseOwner owner)` / `UndoResultParcel undoLatest(UndoRequestParcel, ILeaseOwner)` — 权威撤销
- `ObserverRegistrationParcel addObserver(String packageName, IRuleObserver observer)` / `removeObserver(...)` — 注册即回 `editEnabled/editRevision/generation`
- `ParcelFileDescriptor openImageFileDescriptor(String filePath)` / `String getToolbarHiddenItems(String scope)` / `void log(…)` — 受限图片/配置/日志

旧 `IGodModeManager`/`IObserver` 的 `hasLight/setEditMode/isInEditMode/getAllRules:AppRules/writeRule(Bitmap)` 等已删除，旧 `RuleServiceClient` 亦已删除，其职责按建连/日志/快照/观察/租约/编辑写入/图片拆入七门面，内部只实现新合同。

### descriptor 硬切与粘性 REBOOT_REQUIRED

客户端每次 `ServiceConnection.ensureConnection()`：

```
1. XServiceManager.getService("godmode") 拿到 IBinder
2. remote.getInterfaceDescriptor() 必须 == IRuleService.DESCRIPTOR，否则 REBOOT_REQUIRED
3. IRuleService.asInterface(remote).getServiceIdentity()
   校验 protocol/build/fingerprint 任一不一致 → REBOOT_REQUIRED（粘性，不回退旧 AIDL）
4. identity.serviceState != READY → 按状态等待或记录 ServiceDiagnostic
5. 成功：new Connection(binder, service, epoch= mConnectionEpoch.incrementAndGet())
         + linkToDeath(binderDied → 清当前连接 + 粘性诊断 + 通知监听器)
```

`BUILD_VERSION_CODE` 取 `BuildConfig.VERSION_CODE`（`git rev-list --count HEAD`），客户端与服务端同源时必等，旧 system_server 驻留会在握手被拒绝。

### 快照：只读 SharedMemory + generation + 校验

服务端 `RuleServiceServer.createSnapshot()`：

- `Gson.toJson(AppRules/ActRules)` → `UTF-8 bytes`（>8MiB 抛 `RemoteException`）
- `SharedMemory.create("godmode-"+label, bytes.length)` → `mapReadWrite().put(bytes)` → `setProtect(PROT_READ)` → 返回 `RuleSnapshotParcel{status, packageName, generation, payloadLength, sha256, memory}`
- 空集合 → `SNAPSHOT_EMPTY`，未就绪/异常 → `SNAPSHOT_UNAVAILABLE`

客户端 `RuleReader.readSnapshot()`：

- 校验 `payloadLength` ∈ [0,8MiB] 且 `payloadLength ≤ buffer.remaining()`
- `sha256(bytes).equalsIgnoreCase(snapshot.sha256)` 校验失败则丢弃并记录 `checksum_mismatch`
- `SharedMemory.unmap()` + `memory.close()` 在 `finally` 中释放
- 提升 `mRuleGeneration = max(stored, snapshot.generation)`，用于 `getRulesAtLeast(minGeneration)` 的三轮重试

未就绪时所有读操作返回 `null`/空集合，不伪装空规则为 READY。

### FD mutate：一次性匿名 pipe

客户端 `RuleEditorClient.mutateResult()`（`editor` 包，经 `writeUndoableRule` 等入口调用）：

```java
String requestId = UUID.randomUUID().toString();
String lease = mRestoreLease != null ? mRestoreLease : openLease(OP_MUTATION, packageName);
PipeAsset mainPipe = openPipe(mainBitmap);       // pipe() + GM-FD-Writer 线程写端
PipeAsset modifiedPipe = openPipe(modifiedBitmap);
RuleMutationRequest req = new RuleMutationRequest(op, requestId, lease,
        packageName, gson.toJson(rule), mainPipe.readEnd, modifiedPipe.readEnd,
        value, captureUndo);
RuleMutationResult result = connection.service.mutate(req, mLeaseOwner);
```

- 主图与修改图各建一个匿名 pipe，同时启动 `GM-FD-Writer` 写线程，一次 `mutate()` 携带规则 JSON 与两个可空输入 FD。
- 失败/超时：普通 mutation 按快照对账（`reconcileUncertain` 比对 `contentEquals` / `slotKey`），启用 `captureUndo` 的编辑 mutation 以 `UndoState.topSourceRequestId` 对账，不重放写入。
- 图片管道失败、bitmap 为 `HARDWARE` 的转换、WebP 80% 质量等由 `IncomingImageReader` 在服务端完成。

---

## RuleServiceServer 中央端点

`RuleServiceServer extends IRuleService.Stub`，构造时：

```java
mObserverRegistry = new ObserverRegistry(…)
mLifecycle.transition(LOADING)
mRepository = new RuleRepository(gson, logger, mObserverRegistry)
mHistoryOwners = new EditorHistoryOwnerRegistry(ownerDeaths, releaseSink)
mOperationLeases = new OperationLeaseController(ownerDeaths, listener)
cleanupStaleIncomingFiles() // 清 .incoming-* 残留
mRepository.loadAll(onSuccess → markHealthy + notifyRulesLoaded, onFailure → markError)
mToolbarHiddenItems = mRepository.loadToolbarHiddenItems()
mStarted = true
```

`getServiceIdentity()` 返回当前 `currentServiceState()`（STARTING/READY/FAILED）与指纹；其余方法均先 `areRulesReady()`（`mStarted && READY && isDataLoaded`）否则返回 `BUSY/UNAVAILABLE`。

### 写入分发（mutate 分支）

`mutateInternal()` 要点：

- 工具栏分支：`GLOBAL_SCOPE` + 无 FD + `isModuleUid` 校验，`persistToolbarHiddenItems()` 原子持久化
- 普通分支：校验 `rule.packageName == request.packageName`，`uidOwnsPackage`，`request.leaseToken` 持有 `PersistencePermit`
- `IncomingImageReader.read(fd, packageDir, requestId)` → 有界复制到 `.incoming-*` 常规文件 → 安全解码（>5MiB/超大图/非图片 拒绝）
- 非 `captureUndo` → `mRepository.mutateWrite/Update/Delete/DeleteAll()`；`captureUndo` → 先 `mHistoryOwners.acquireOrCreate` 再 `mutateWriteUndoable(..., historyScope, requestId)`
- 成功后 `finally` 回收 bitmap + `permit.close()`（`compareAndSet` 保证只一次 `finishPersistence`）

关闭：`RuleServiceServer.shutdown()` 按序 `mOperationLeases.shutdownAndDrain()` → `mHistoryOwners.shutdownAndDrain()` → `mObserverRegistry.shutdown()` → `mRepository.shutdown()`，确保已发放 permit 完成后再关闭仓库。

---

## RuleRepository 规则仓库（唯一写入权威）

整合 `RuleCache`（内存 + RWLock + 单调 `generation`）与 `RuleStore`（原子 `renameTo` + 权限设置），所有写操作在 `mSnapshotMutationLock` 内"先落盘、再提交、再发布"。

### RuleCache（内存权威）

- `ReentrantReadWriteLock`：`getAllRules/getRules/size` 持读锁，`prepareApply/commitApply/prepareDelete/commitDelete` 持写锁
- `proposedGeneration()` 取 `max(now, mGeneration+1)` 的单调时间戳，`commitGeneration()` 仅递增
- `prepareApply()` 构建候选 `ActRules` 与 `gson.toJson(candidate)`，处理 `alias` 保留与 `beforeRule/appliedRule` 克隆；commit 前失败可直接丢弃候选，不污染权威
- `findRuleIndex()` 对历史重复 slot 保留最后写入为目标
- `snapshotActRules()` 深度克隆，防止调用方篡改缓存

### RuleStore（原子持久化）

```
persistNow(packageName, json, generation):
  synchronized(mGenerationLock) { if stale(=deletedGeneration) → 丢弃 }
  ensureDir(/data/misc/godmode/{package}) + setPermissions(PRIVATE_DIR_MODE)
  write tmp {package}.rule.tmp + setPermissions(PRIVATE_FILE_MODE)
  tmp.renameTo(ruleFile) else 删除 tmp 并抛异常
```

- 加载：`loadAllRules()` 扫描 `getBaseDir()` 下每个 `{package}/`，`gson.fromJson`，损坏按 `JsonSyntaxException` 隔离为 `.quarantine-{pkg}-{uuid}`，空规则目录删除
- 孤儿清理：`cleanAllOrphanImages(protectedPaths)` 每 120s 调度，`Handler.hasMessages` 防重复，仅删除未被 `RuleRecord.imagePath/modImagePath` 与 `AuthoritativeUndoJournal.protectedPaths` 引用的 `.webp`
- 空文件防护：`getAppRuleFilePath()` 在文件不存在时抛 `FileNotFoundException`，不创建空文件

### 发布与通知

- 写成功后 `mObserverRegistry.notifyObserverRuleChanged(packageName, generation)`，读侧通过 generation 对账
- `getGeneration()` / `getAllRulesSnapshot()` / `getRulesSnapshot()` 均在 `mSnapshotMutationLock` 内读取，保证快照与 generation 原子一致

---

## ObserverRegistry 观察者管理

```java
// 旧: HashMap<String, IBinder> 每包仅一观察者
// 新: HashMap<String, HashMap<IBinder, ObserverProxy>> 每包多观察者
// + RemoteCallbackList<IRuleObserver> + period 轮询死观察者清理
```

- `ObserverProxy` 包装 `(packageName, IRuleObserver)`，注册以 `observer.asBinder()` 去重
- `notifyObserverRuleChanged(package, generation)` 仅通知包名相等或 `"*"`（管理端）
- `addObserver()` 返回 `ObserverRegistrationParcel{status, editEnabled, editRevision, ruleGeneration}` 供客户端对齐
- `ServiceObserver`（client）`implements ObserverCenter.ObserverCallback`，在 Binder 线程收回调，经 `Handler(Looper.getMainLooper())` 桥接到 `RuleManager.acceptServiceSnapshot()` → `EventBus post RulesChangedEvent`（显式 old/new 快照，唯一发布端）→ `RuleLifecycleManager` 消费；观察者注册与编辑投影直调 `ObserverCenter`，快照解码直调 `RuleReader`，不再经统一 Client 中转

---

## ServiceConnection 懒加载 + Binder 重连

DCL 单例 + `ensureConnection()` 按需重连：

```
ServiceConnection.getDefault() → ensureConnection()
  ├─ 快速路径: mConnection != null && binder.isBinderAlive() && READY
  └─ 慢速路径(加锁): connectWithRetry() → descriptor → getServiceIdentity
     → 校验失败 → markRebootRequired(REBOOT_REQUIRED 粘性)
     → 校验通过 → linkToDeath(onBinderDied → clearConnectionStateLocked + epoch++)
     → reregisterObservers() + flushPendingLogs
```

- `connectWithRetry()`：`XServiceManager.pingBridge()` 前置探测 → `getService("godmode")`；失败记 `buildBridgeDiagnostic()`；后台 3 次 / 主线程 1 次（80ms/160ms 退避，sleep 避 UI 卡顿）
- 错误诊断：`ServiceDiagnostic{Type, summary, technicalDetail, userMessage}` 分层——`BRIDGE_UNAVAILABLE` / `DESCRIPTOR_MISMATCH` / `CONTRACT_MISMATCH` / `BINDER_DIED` / `OPERATION_BUSY` / `COMMIT_UNCERTAIN`；底层 `RemoteException` 仅写持久化日志，UI 只显示简明建议
- 快照 API：`RuleReader` 的 `getAllRulesAtLeast(minGeneration)` / `getRulesAtLeast(pkg, minGen)` 最多 3 轮，generation 未满足重读
- mutation：`RuleEditorClient` 普通写入按快照 `containsCommittedRule/contentEquals` 对账，`captureUndo` 按 `topSourceRequestId` 对账；`UNCERTAIN` 保留投影
- 日志：`LogBridge.installProcessLogging(pkg)` 将 `Logger` 与 `XServiceManager.LogDelegate` 统一桥接到 `forwardLog` → `IRuleService.log()` → `GodModeLog.write()`

### Binder 死亡与重注册

`onBinderDied(dead)` 仅清理 `mConnection == dead` 的那条连接，epoch++，清租约与 generation，观察者 `clearRemote()`，等待下次 `ensureConnection()` 重连重注册；不自动恢复编辑许可。

---

## 权限与包作用域

| 校验目标 | 实现 | 用途 |
|---------|------|------|
| 单包管理员操作 | `isModuleUid(Binder.getCallingUid())` | `hasLight/getAllRulesSnapshot/addObserver(*)` 等 |
| 目标或管理 | `uidOwnsPackage(callingUid, packageName)` | `getRulesSnapshot/mutate/undo/openOperation(OP_MUTATION)` |
| 工具栏配置 | `GLOBAL_SCOPE` + `isModuleUid` 写；读按管理/目标分域 | `getToolbarHiddenItems` 管理读 `*`，目标读自身包 |
| 共享 UID | `uidOwnsPackage` 兼容 sharedUid，但不宣称进程级包身份 | 目标校验只到 UID 拥有包一级 |

`PermissionEnforcer` 通过 `PackageManager.getPackagesForUid(getCallingUid())` 获取调用方真实包集合，不可伪造。

---

## 文件存储结构（与 6.8 一致，写入路径改为 FD 管道）

```
/data/misc/godmode/
├── toolbar_prefs.json
├── godmodepro.log / godmodepro.log.bak  # 2MB 轮转
├── com.example.app/
│   ├── com.example.app.rule              # 40 字段扁平 JSON（含 imagePath/modImagePath）
│   ├── 1712345678.webp                   # 主图（pipe → .incoming → 解码 → 正式文件）
│   ├── 1712345679.webp                   # 修改图（同上，缺失不影响主图提交）
│   └── .incoming-* (已在 finally 清理)
└── ...
```

- 图片大小上限 `MAX_IMAGE_FILE_SIZE_BYTES = 5MB`，`HARDWARE` 需转 `ARGB_8888` 后压缩
- 路径穿越校验：`getCanonicalPath().startsWith(getBaseDir().getCanonicalPath()) && endsWith(.webp)`，解压/恢复同样校验
- `persistToolbarHiddenItems` 与规则文件同为原子 `rename`，`setPermissions` 保证跨进程可读

---

## 备份与恢复（维护租约 + 逐条原子）

`RuleBackupManager` 调度（`backup/`）：

### 备份（OP_BACKUP 独占读租约）

```
backupRules():
  openOperation(OP_BACKUP, null) → BUSY 则拒绝
  getAllRulesSnapshot() 重读权威快照
  openImageFileDescriptor(imagePath) 受限 FD 导出 → ZipUtils.compress(.gzip)
  closeOperation(token) 释放
  # 租约期间所有 mutate 返回 BUSY
```

### 恢复（OP_RESTORE 维护租约 + 逐条原子）

```
restoreRules(zipUri):
  要求编辑已关闭且无未完成 mutation 才可 open(OP_RESTORE)
  ZipUtils.uncompress(app cache/restore) + canonical 校验防 Zip Slip
  对每条 RuleRecord:
    resolveRestoredFile(image/modImage) 合格校验 + 安全解码（6.11 起与 IPC 写入口同标准：
    超限拒绝而非降采样放行，失败按既有按条目拒绝通道处理）
    writeRule(pkg, rule, snapshot) 需新图片与规则文件同时落盘成功才发布
    损坏/缺失/越界 → 仅拒绝当条
  # 期间所有 mutate 返回 BUSY；失败不伪造空规则目录
```

主图由 `writeRule(snapshot)` 在服务端保存（不再单独 `saveImageFile` 二次保存），修改图先保存并回填 `modImagePath` 再与主图同批提交，避免孤儿文件与异步顺序不一致。

---

## 关键类索引（post-6.11.0）

| 类名 | 角色 | 所在包 |
|------|------|--------|
| `IRuleService` | 唯一 AIDL 合同（含 identity/lease/mutate/undo/snapshot/observer） | `ipc/contract` |
| `RuleServiceContract` | 合同常量（descriptor/fingerprint/protocol/build/op/result） | `ipc` |
| `ServiceConnection` | DCL 单例 + 握手 + Binder 重连 + 观察者重注册（旧 Client 建连职责） | `ipc` |
| `LogBridge` | `installProcessLogging/forwardLog` 日志桥接（旧 Client 日志职责） | `ipc` |
| `RuleReader` | SharedMemory 读取 + sha256 校验 + 快照 API（旧 Client 读职责） | `ipc` |
| `ObserverCenter` | 观察者注册 + `ObserverCallback` + `ClientEditState` 编辑投影归属（旧 Client 观察职责） | `ipc` |
| `LeaseHub` | 短租约开/关入口（旧 Client 租约职责） | `ipc` |
| `RuleEditorClient` | FD mutate + 对账 + `writeUndoableRule/undoLatest`（旧 Client 写职责） | `editor` |
| `ImageStore` | 受限图片 FD 导出（旧 Client 图片职责） | `ipc` |
| `RuleServiceServer` | `IRuleService.Stub` 权威实现 | `control` |
| `OperationLeaseController/Coordinator/OperationLeaseParcel` | 短租约调度与持久化 permit | `control/ipc/contract` |
| `EditorHistoryOwnerRegistry` | 历史作用域（owner / editRevision epoch）生命 | `control` |
| `AuthoritativeUndoJournal` | 容量 10 内存撤销账本（lineage/指纹/图片保活） | `control` |
| `RuleRepository` | 统一仓库（RuleCache+RuleStore+generation+发布） | `control` |
| `IncomingImageReader` | pipe → `.incoming-*` → 解码 → 发布 | `control` |
| `ObserverRegistry/IRuleObserver` | 跨进程观察者（IRuleObserver 替代旧 IObserver） | `control/ipc/contract` |
| `ServiceDiagnostic/DiagnosticMessages` | 结构化诊断与用户建议（6.11 起 12 态全覆盖） | `ipc` |

> 租约 CLOSING、撤销 CAS、图片保活与恢复的完整状态机见 [撤销与租约](撤销与租约)。
