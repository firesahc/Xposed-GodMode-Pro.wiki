# XServiceManager 详解

> **版本与权威性：** 本页反映当前主线 **v6.10.x** 集成的 XServiceManager。规范性设计以主仓库 [`docs/`](https://github.com/firesahc/Xposed-GodMode-Pro/tree/main/docs) 为准。历史实现对比仍保留，但所指"当前"均为 6.10.x。

## 概述

XServiceManager 是 **v6.10.x** 在 `system_server` 中暴露常驻 `IRuleService`（`godmode`）的底层桥。它的目标不是向系统 `ServiceManager` 真正注册一个新服务名（如旧方案），而是复用系统已有的 `clipboard` Binder 通道，通过私有事务码查询 GodModePro 自己维护的服务表。**6.10 的新合同 `IRuleService` 仍复用此桥**，`ServiceConnection.getDefault().ensureConnection()` 先经 `XServiceManager` 拿 `IBinder`，再做 `descriptor + ServiceIdentity` 硬切（6.10 时为 `RuleServiceClient.ensureConnection()`，6.11 起拆为 `ServiceConnection` 等职责门面真单例）。它的目标不是向系统 `ServiceManager` 真正注册一个新服务名（如旧方案），而是复用系统已有的 `clipboard` Binder 通道，通过私有事务码查询 GodModePro 自己维护的服务表。

当前实现的关键点（6.10 视角）：

- `RuleServiceServer` 仍运行在 `system_server`，但实现面已从旧 `IGodModeManager.Stub` 切换为 `IRuleService.Stub`，负责规则缓存、持久化、租约与撤销账本。
- `XServiceManager.initForSystemServer()` 只在真实 `system_server` 进程生效，返回 `boolean` 表示是否成功；`ServiceBootstrapper.bootstrap()` 会据此打日志（失败经 `getLastError()` 暴露）。
- 自定义服务存入 XServiceManager 内部 `sCache`，例如 `"godmode" -> RuleServiceServer(IRuleService)`。
- 客户端通过 `ServiceManager.checkService("clipboard")` 拿到系统 clipboard Binder，然后发送 XServiceManager 私有事务码；上层 `ServiceConnection` 在此之上做 `descriptor + ServiceIdentity{fingerprint}` 硬切（6.10 时为 `RuleServiceClient`）。
- `system_server` 内 Hook `android.content.IClipboard$Stub.onTransact()`，只拦截私有事务码（`TRANSACTION_ping` / `TRANSACTION_getService` / `TRANSACTION_getStatus`），普通剪贴板事务保持系统原始路径。

这套实现避免了旧方案替换全局 clipboard Binder 带来的副作用，尤其降低浏览器、WebView 或依赖剪贴板服务的应用在 Android 10 上受到影响的风险。

## 工作原理

```
┌──────────────────────────────────────────────────────────────┐
│                         目标 App 进程                         │
│                                                              │
│  XServiceManager.pingBridge() / getService() /               │
│    getRemoteBridgeStatus()                                   │
│        │                                                     │
│        ▼                                                     │
│  ServiceManager.checkService("clipboard")                    │
│        │                                                     │
│        ▼                                                     │
│  clipboard Binder.transact(TRANSACTION_xxx, data, reply, 0)  │
└───────────────────────┬──────────────────────────────────────┘
                        │ Binder IPC
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                       system_server 进程                      │
│                                                              │
│  IClipboard.Stub.onTransact(code, data, reply, flags)        │
│        │                                                     │
│        ├─ code == 0x5F584447 (TRANSACTION_ping)              │
│        │     └─ handlePingTransaction() → reply.writeInt(1)  │
│        │                                                     │
│        ├─ code == 0x5F584453 (TRANSACTION_getStatus)         │
│        │     └─ handleGetStatusTransaction()                 │
│        │          └─ write BridgeStatus{ bridgeInstalled,    │
│        │               systemServer, serviceCount, error }   │
│        │                                                     │
│        ├─ code == 0x5F584D53 (TRANSACTION_getService)        │
│        │     └─ handleGetServiceTransaction()                │
│        │          └─ reply.writeStrongBinder(sCache[name])   │
│        │                                                     │
│        └─ 其他事务码                                         │
│              └─ 交还原始 IClipboard 实现继续处理              │
│                                                              │
│  sCache (synchronized):                                      │
│    "godmode" -> RuleServiceServer                            │
└──────────────────────────────────────────────────────────────┘
```

## 核心类

| 类 | 职责 |
|----|------|
| `XServiceManager` | 主入口：初始化 Hook、注册服务、查询服务、桥接诊断 |
| `BridgeStatus` | 桥接状态快照：`bridgeInstalled`/`systemServer`/`registeredServiceCount`/`lastError` |
| `XServiceManager.LogDelegate` | 将 XServiceManager 日志桥接到宿主日志系统 |
| `ServiceFetcher<T>` | 延迟创建服务的工厂接口 |

## 私有事务码

XServiceManager 定义三种私有事务码：

```java
// ping — 探测桥接是否存活
private static final int TRANSACTION_ping =
        ('_' << 24) | ('X' << 16) | ('P' << 8) | 'G';
// getService — 查询自定义服务
private static final int TRANSACTION_getService =
        ('_' << 24) | ('X' << 16) | ('S' << 8) | 'M';
// getStatus — 获取桥接诊断状态
private static final int TRANSACTION_getStatus =
        ('_' << 24) | ('X' << 16) | ('S' << 8) | 'T';
```

逐字节展开：

| 事务码 | 字符 | 十六进制值 | 用途 |
|--------|------|-----------|------|
| `TRANSACTION_ping` | `_XPG` | `0x5F585047` | 探测桥接存活 |
| `TRANSACTION_getService` | `_XSM` | `0x5F584D53` | 查询已注册服务 |
| `TRANSACTION_getStatus` | `_XST` | `0x5F585354` | 获取桥接诊断状态 |

Android 普通 Binder 调用常用事务码位于低位范围。XServiceManager 使用高位魔法码，目的是尽量避免和系统 clipboard 自身事务码冲突。只有事务码完全等于上述三个值时，Hook 才会接管请求并处理。

## initForSystemServer()

`initForSystemServer()` 是 system_server 侧入口。它返回 `boolean` 表示初始化是否成功，使用 `AtomicBoolean` 做幂等保护（失败后可重试，成功后跳过），并通过 UID 与进程名确认当前进程确实是 `system_server`。

```java
public static boolean initForSystemServer() {
    if (sInited.get()) return true;        // 已成功初始化 → 快速返回
    if (!isSystemServerProcess()) {
        setLastError("initForSystemServer called from non-system_server process");
        return false;
    }
    try {
        installClipboardTransactionHook();
        sInited.set(true);
        sLastError = null;
        return true;
    } catch (Throwable e) {
        setLastError("install clipboard bridge failed: " + e.getMessage());
        return false;
    }
}
```

**关键变化（自 `f75f991a`）：**

| 旧方案 | 新方案 |
|--------|--------|
| 返回 `void`，失败无感知 | 返回 `boolean`，调用方可判断是否成功 |
| `sInited` 一次设置后不可重试 | 失败后可重试，成功后 `sInited.get()` 快速返回 |
| 失败信息仅输出 logcat | 失败信息通过 `getLastError()` 暴露给调用方 |
| 无全局 `sLastError` 记录 | 所有错误统一写入 `sLastError`，支持后续查询 |

### 进程验证

```java
private static boolean isSystemServerProcess() {
    if (Process.myUid() != Process.SYSTEM_UID) {
        return false;
    }
    try (BufferedReader r = new BufferedReader(
            new FileReader(String.format(Locale.US,
                    "/proc/%d/cmdline", Process.myPid())))) {
        String processName = r.readLine();
        if (processName == null) return false;
        return "system_server".equals(processName.replace("\0", "").trim());
    } catch (IOException ignored) {
        return false;
    }
}
```

两层校验分别限制 UID 和实际进程名：

- UID 必须是 `Process.SYSTEM_UID`。
- `/proc/<pid>/cmdline` 必须等于 `system_server`。

非 system_server 进程调用注册 API 会被忽略并记录 warning，避免普通应用错误地向服务表写入 Binder。

## clipboard 私有事务 Hook

当前主路径通过 Xposed Hook `IClipboard.Stub.onTransact()`，支持三种私有事务码的分发处理：

```java
private static void installClipboardTransactionHook() {
    Class<?> clipboardStubClass = XposedHelpers.findClass(
            "android.content.IClipboard$Stub", ClassLoader.getSystemClassLoader());
    XposedHelpers.findAndHookMethod(clipboardStubClass, "onTransact",
            int.class, Parcel.class, Parcel.class, int.class, new XC_MethodHook() {
                @Override
                protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
                    int code = (int) param.args[0];
                    if (code != TRANSACTION_ping
                            && code != TRANSACTION_getService
                            && code != TRANSACTION_getStatus) {
                        return;  // 非私有事务 → 交还系统
                    }
                    Parcel data = (Parcel) param.args[1];
                    Parcel reply = (Parcel) param.args[2];
                    if (reply == null) return;
                    try {
                        switch (code) {
                            case TRANSACTION_ping:
                                if (handlePingTransaction(data, reply))
                                    param.setResult(true);
                                break;
                            case TRANSACTION_getService:
                                if (handleGetServiceTransaction(data, reply))
                                    param.setResult(true);
                                break;
                            case TRANSACTION_getStatus:
                                if (handleGetStatusTransaction(data, reply))
                                    param.setResult(true);
                                break;
                        }
                    } catch (Throwable t) {
                        setLastError("handle clipboard transaction failed: " + t.getMessage());
                        reply.writeException(...);
                        param.setResult(true);
                    }
                }
            });
}
```

Hook 的边界非常窄：

- 只在 `code == TRANSACTION_ping / _getService / _getStatus` 时处理。
- `reply == null` 时放弃处理，避免破坏调用方语义。
- 处理过程中任何异常都被捕获并写入 `reply.writeException()`，同时通过 `setLastError()` 记录诊断信息。
- 所有普通剪贴板事务码不修改参数、不设置结果，继续由系统原始实现处理。
- 新增 `TRANSACTION_ping` 和 `TRANSACTION_getStatus` 两种诊断事务（自 `f75f991a`）。

## 服务注册

### registerService()

`registerService()` 注册服务工厂，适合依赖系统 `Context` 的服务：

```java
XServiceManager.registerService("godmode",
        (XServiceManager.ServiceFetcher<Binder>) RuleServiceServer::new);
```

**注册行为随阶段变化（自 `f75f991a`）：**

| 阶段 | 行为 |
|------|------|
| `flushRegisteredServices()` 之前 | 仅存入 `SERVICE_FETCHERS`，延迟创建 |
| `flushRegisteredServices()` 之后 | 立即获取系统 `Context` 创建服务并写入 `sCache` |

这一变化解决了旧方案中 `registerService()` 在 flush 后调用导致服务永远不被创建的竞态问题。

### flushRegisteredServices()

GodModePro 在 `ServiceBootstrapper.bootstrap()` 中主动调用 `flushRegisteredServices()`：

```java
XServiceManager.initForSystemServer();
XServiceManager.registerService("godmode",
        (XServiceManager.ServiceFetcher<Binder>) RuleServiceServer::new);
XServiceManager.flushRegisteredServices();
```

`flushRegisteredServices()` 获取系统 `Context`，遍历 `SERVICE_FETCHERS` 创建服务，并写入 `sCache`。该操作是幂等的，`sCache` 中已存在的服务会被跳过。flush 完成后设置 `sFlushed = true`，后续 `registerService()` 调用会立即创建服务。

### addService()

`addService(name, service)` 将已创建的 Binder 直接写入 `sCache`。它适合不依赖系统 `Context` 的简单服务。GodModePro 当前主服务使用 `registerService()`，因为 `RuleServiceServer` 需要 system_server 上下文和持久化目录能力。

## 桥接诊断 API（自 `f75f991a`）

自 `f75f991a` 起新增三种 API，用于系统服务桥接的存活探测和故障诊断。

### pingBridge()

探测 clipboard 私有事务桥接是否存活：

```java
public static boolean pingBridge() {
    IBinder delegateService = checkService("clipboard");
    if (delegateService == null) {
        setLastError("cannot access delegate service: clipboard is null");
        return false;
    }
    Parcel data = Parcel.obtain(), reply = Parcel.obtain();
    data.writeInterfaceToken(DESCRIPTOR);
    if (!delegateService.transact(TRANSACTION_ping, data, reply, 0)) {
        setLastError("clipboard bridge did not handle XServiceManager ping");
        return false;
    }
    reply.readException();
    boolean ok = reply.readInt() == 1;
    return ok;
}
```

system_server 侧处理极为简单：

```java
private static boolean handlePingTransaction(Parcel data, Parcel reply) {
    data.enforceInterface(DESCRIPTOR);
    reply.writeNoException();
    reply.writeInt(1);  // 返回 1 表示存活
    return true;
}
```

`pingBridge()` 是 `getService()` 的前置探测，避免在桥接未就绪时发起真正的服务查询。`ServiceConnection` 内部 `connectWithRetry()` 在每次重试前调用 `pingBridge()` 判断桥接状态（6.10 时为 `RuleServiceClient.connectWithRetry()`）。

### getRemoteBridgeStatus()

获取远程桥接的详细诊断状态：

```java
@Nullable
public static BridgeStatus getRemoteBridgeStatus() {
    IBinder delegateService = checkService("clipboard");
    // ... 发送 TRANSACTION_getStatus ...
    BridgeStatus status = readBridgeStatus(reply);
    return status;
}
```

返回的 `BridgeStatus` 包含四个诊断维度：

| 字段 | 类型 | 含义 |
|------|------|------|
| `bridgeInstalled` | `boolean` | 桥接 Hook 是否安装成功 |
| `systemServer` | `boolean` | 是否运行在 system_server 进程 |
| `registeredServiceCount` | `int` | 当前注册的自定义服务数量 |
| `lastError` | `String?` | 最近一次错误信息 |

system_server 侧通过 `getBridgeStatus()` 快照当前状态并写入 Parcel 返回：

```java
private static BridgeStatus getBridgeStatus() {
    synchronized (sLock) {
        return new BridgeStatus(sInited.get(), isSystemServerProcess(),
                sCache.size(), sLastError);
    }
}
```

### getLastError()

获取最近一次错误信息，用于诊断桥接失败原因：

```java
@Nullable
public static String getLastError() {
    return sLastError;
}
```

所有可能失败的操作（`initForSystemServer`、`pingBridge`、`getService`、`getRemoteBridgeStatus`、`registerService` 等）在错误路径上都会调用 `setLastError()` 记录人类可读的错误描述。

### isBridgeInstalled()

判断桥接 Hook 是否已安装：

```java
public static boolean isBridgeInstalled() {
    return sInited.get();
}
```

## 服务检索

目标应用通过 `getService("godmode")` 查询服务：

```java
public static IBinder getService(String name) {
    IBinder delegateService = checkService("clipboard");
    // ...
    delegateService.transact(TRANSACTION_getService, data, reply, 0);
    reply.readException();
    return reply.readStrongBinder();
}
```

**自 `f75f991a` 起的增强：**

- 增加 `transact` 返回值检查：`!delegateService.transact(...)` 时记录 `setLastError()` 并返回 null
- 增加 Binder 是否为 null 的检查：`reply.readStrongBinder()` 为 null 时记录 `"service %s is not registered"`
- 异常时使用 `e.getCause()` 解包 `InvocationTargetException` 获取真实错误信息

system_server 侧处理：

```java
private static boolean handleGetServiceTransaction(
        @NonNull Parcel data, @NonNull Parcel reply) throws RemoteException {
    data.enforceInterface(DESCRIPTOR);
    String name = data.readString();
    reply.writeNoException();
    IBinder binder = getServiceInternal(name);  // synchronized 访问
    reply.writeStrongBinder(binder);
    return true;
}
```

如果服务不存在，`reply.writeStrongBinder(null)` 返回空 Binder，客户端会得到 `null` 并走自身兜底逻辑。

`getServiceInterface(name)` 是 `getService(name)` 的类型化封装。它读取服务接口描述符并反射调用对应 AIDL `Stub.asInterface(IBinder)`。

## 与旧方案的差异

旧方案通过动态代理替换系统 `IServiceManager`，在 `addService("clipboard")` 或 `checkService("clipboard")` 路径上把 clipboard Binder 包装为 `BinderDelegateService`。这会让普通应用拿到的 clipboard Binder 也经过 GodModePro 的代理层，风险面较大。

当前方案的变化：

| 项目 | 旧方案 | 当前方案 |
|------|--------|----------|
| 自定义事务入口 | 包装后的 clipboard Binder | 原始 `IClipboard.Stub.onTransact` Hook |
| 普通剪贴板调用 | 经过代理 Binder 再转发 | 完全交给系统原始实现 |
| ServiceManager 替换 | 替换 `ServiceManager.sServiceManager` | 主路径不替换 |
| 竞态处理 | 关注 clipboard 注册早晚和 SELinux addService 拒绝 | 关注 Hook 是否安装在 system_server |
| 浏览器影响面 | 较大，可能影响未加入模块作用域的浏览器 | 较小，只处理私有事务码 |
| 线程安全 | 非线程安全 | `sLock` 保护 `sCache`/`SERVICE_FETCHERS` |
| 服务延迟创建 | 仅在首次检测到 clipboard 时创建 | flush 后立即创建，后续注册即时创建 |
| 桥接健康探测 | 无 | `pingBridge()` / `getRemoteBridgeStatus()` |
| `initForSystemServer` 返回值 | `void` | `boolean`，调用方可判断成败 |
| 错误诊断 | 仅有 logcat 日志 | `getLastError()` + `BridgeStatus` 结构化信息 |

旧路径兼容结构（`BinderDelegateService`、`createClipboardServiceDelegate()`、`cacheLateWrappedClipboard()`、`XServiceManagerService`）已随 v6.3.0+ 清理移除，当前 `initForSystemServer()` 仅依赖 clipboard 私有事务 Hook。

## 错误处理与边界

| 边界情况 | 处理方式 |
|----------|----------|
| 非 system_server 初始化 | 记录 warning，`setLastError()`，返回 false |
| 重复初始化 | `AtomicBoolean.get()` 快速返回 true（成功后）或可重试（失败后） |
| 找不到 `IClipboard$Stub` 或 Hook 失败 | 捕获异常，`setLastError()`，返回 false |
| 私有事务 `reply == null` | 不处理，交回原始逻辑 |
| 服务未注册 | 返回 null Binder，`setLastError()` 记录具体服务名 |
| 服务创建失败 | 记录 error，`setLastError()`，跳过该服务 |
| 无法获取系统 Context | `flushRegisteredServices()` 记录 error 并返回 |
| 客户端无法访问 clipboard Binder | `pingBridge()`/`getService()`/`getRemoteBridgeStatus()` 均返回 null/false，`setLastError()` |
| 私有事务处理异常 | 捕获后写入 `reply.writeException()`，`setLastError()`，`param.setResult(true)` |
| `registerService()` 在 flush 后创建失败 | `setLastError()`，不影响已有服务 |

XServiceManager 的设计优先保证系统稳定性：桥接失败时让 GodModePro 的 IPC 不可用，而不是影响系统剪贴板或其他系统服务。

## 日志接入

XServiceManager 默认使用内部日志委托。GodModePro 在 `ServiceBootstrapper.bootstrap()` 中调用 `setLogDelegate()`，将日志转发到统一 `Logger`：

```java
XServiceManager.setLogDelegate(new XServiceManager.LogDelegate() {
    @Override public void d(String tag, String msg) { Logger.d(tag, msg); }
    @Override public void i(String tag, String msg) { Logger.i(tag, msg); }
    @Override public void w(String tag, String msg) { Logger.w(tag, msg); }
    @Override public void w(String tag, String msg, Throwable tr) { Logger.w(tag, msg, tr); }
    @Override public void e(String tag, String msg) { Logger.e(tag, msg); }
    @Override public void e(String tag, String msg, Throwable tr) { Logger.e(tag, msg, tr); }
});
```

常用排查点：

- `logcat -s XServiceManager:D ModuleBootstrap:D RuleServiceServer:I`
- 统一文件日志：`/data/misc/godmode/godmodepro.log`（所有进程汇入同一文件）
- 成功安装桥接时会出现类似 `clipboard transaction bridge installed` 的日志。
