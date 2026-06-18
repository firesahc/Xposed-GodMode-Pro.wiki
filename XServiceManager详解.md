# XServiceManager 详解

## 概述

XServiceManager 是 GodModePro 在 `system_server` 中暴露常驻 Binder 服务的基础设施。它的目标不是向系统 `ServiceManager` 真正注册一个新服务名，而是复用系统已有的 `clipboard` Binder 通道，通过私有事务码查询 GodModePro 自己维护的服务表。

当前实现的关键点：

- `RuleServiceServer` 仍运行在 `system_server`，负责规则缓存、持久化和观察者通知。
- `XServiceManager.initForSystemServer()` 只在真实 `system_server` 进程生效。
- 自定义服务存入 XServiceManager 内部 `sCache`，例如 `"godmode" -> RuleServiceServer`。
- 客户端通过 `ServiceManager.checkService("clipboard")` 拿到系统 clipboard Binder，然后发送 XServiceManager 私有事务码。
- `system_server` 内 Hook `android.content.IClipboard$Stub.onTransact()`，只拦截私有事务码，普通剪贴板事务保持系统原始路径。

这套实现避免了旧方案替换全局 clipboard Binder 带来的副作用，尤其降低浏览器、WebView 或依赖剪贴板服务的应用在 Android 10 上受到影响的风险。

## 工作原理

```
┌──────────────────────────────────────────────────────────────┐
│                         目标 App 进程                         │
│                                                              │
│  XServiceManager.getService("godmode")                       │
│        │                                                     │
│        ▼                                                     │
│  ServiceManager.checkService("clipboard")                    │
│        │                                                     │
│        ▼                                                     │
│  clipboard Binder.transact(0x5F584D53, data, reply, 0)       │
└───────────────────────┬──────────────────────────────────────┘
                        │ Binder IPC
                        ▼
┌──────────────────────────────────────────────────────────────┐
│                       system_server 进程                      │
│                                                              │
│  IClipboard.Stub.onTransact(code, data, reply, flags)        │
│        │                                                     │
│        ├─ code == 0x5F584D53                                 │
│        │     └─ XServiceManager.handleGetServiceTransaction  │
│        │          ├─ data.enforceInterface(DESCRIPTOR)       │
│        │          ├─ name = data.readString()                │
│        │          └─ reply.writeStrongBinder(sCache[name])   │
│        │                                                     │
│        └─ 其他事务码                                         │
│              └─ 交还原始 IClipboard 实现继续处理              │
│                                                              │
│  sCache:                                                     │
│    "godmode" -> RuleServiceServer                            │
└──────────────────────────────────────────────────────────────┘
```

## 核心类

| 类 | 职责 |
|----|------|
| `XServiceManager` | 主入口：初始化 Hook、注册服务、查询服务 |
| `XServiceManager.LogDelegate` | 将 XServiceManager 日志桥接到宿主日志系统 |
| `ServiceFetcher<T>` | 延迟创建服务的工厂接口 |
| `XServiceManagerService` | 兼容旧路由模型的 Binder 处理器，当前私有事务由公共处理函数直接完成 |
| `BinderDelegateService` | 旧 clipboard 包装方案的兼容类，当前主路径不再替换全局 clipboard Binder |

## 私有事务码

```java
private static final int TRANSACTION_getService =
        ('_' << 24) | ('X' << 16) | ('S' << 8) | 'M';
```

逐字节展开：

| 字节位置 | 字符 | 十六进制 |
|----------|------|----------|
| bits 24-31 | `_` | `0x5F` |
| bits 16-23 | `X` | `0x58` |
| bits 8-15 | `S` | `0x53` |
| bits 0-7 | `M` | `0x4D` |
| 合并值 | `_XSM` | `0x5F584D53` |

Android 普通 Binder 调用常用事务码位于低位范围。XServiceManager 使用 `_XSM` 作为高位魔法码，目的是尽量避免和系统 clipboard 自身事务码冲突。只有事务码完全等于 `TRANSACTION_getService` 时，Hook 才会接管请求。

## initForSystemServer()

`initForSystemServer()` 是 system_server 侧入口。它使用 `AtomicBoolean` 做幂等保护，并通过 UID 与进程名确认当前进程确实是 `system_server`。

```java
public static void initForSystemServer() {
    if (!sInited.compareAndSet(false, true)) return;
    if (!isSystemServerProcess()) {
        sLog.w(TAG, "initForSystemServer called from non-system_server process");
        return;
    }
    installClipboardTransactionHook();
}
```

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

当前主路径通过 Xposed Hook `IClipboard.Stub.onTransact()`：

```java
private static void installClipboardTransactionHook() {
    Class<?> clipboardStubClass = XposedHelpers.findClass(
            "android.content.IClipboard$Stub", ClassLoader.getSystemClassLoader());
    XposedHelpers.findAndHookMethod(clipboardStubClass, "onTransact",
            int.class, Parcel.class, Parcel.class, int.class, new XC_MethodHook() {
                @Override
                protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
                    int code = (int) param.args[0];
                    if (code != TRANSACTION_getService) {
                        return;
                    }
                    Parcel data = (Parcel) param.args[1];
                    Parcel reply = (Parcel) param.args[2];
                    if (reply == null) {
                        return;
                    }
                    if (handleGetServiceTransaction(data, reply)) {
                        param.setResult(true);
                    }
                }
            });
}
```

Hook 的边界非常窄：

- 只在 `code == TRANSACTION_getService` 时处理。
- `reply == null` 时放弃处理，避免破坏调用方语义。
- 处理成功后 `param.setResult(true)`，阻止原始 `IClipboard` 继续解析这个私有事务。
- 所有普通剪贴板事务码不修改参数、不设置结果，继续由系统原始实现处理。

## 服务注册

### registerService()

`registerService()` 注册服务工厂，适合依赖系统 `Context` 的服务：

```java
XServiceManager.registerService("godmode",
        (XServiceManager.ServiceFetcher<Binder>) RuleServiceServer::new);
```

服务工厂先存入 `SERVICE_FETCHERS`，不会立即创建 Binder。

### flushRegisteredServices()

GodModePro 在 `HookLauncher.bootstrapSystemService()` 中主动调用 `flushRegisteredServices()`：

```java
XServiceManager.initForSystemServer();
XServiceManager.registerService("godmode",
        (XServiceManager.ServiceFetcher<Binder>) RuleServiceServer::new);
XServiceManager.flushRegisteredServices();
```

`flushRegisteredServices()` 获取系统 `Context`，遍历 `SERVICE_FETCHERS` 创建服务，并写入 `sCache`。该操作是幂等的，`sCache` 中已存在的服务会被跳过。

### addService()

`addService(name, service)` 将已创建的 Binder 直接写入 `sCache`。它适合不依赖系统 `Context` 的简单服务。GodModePro 当前主服务使用 `registerService()`，因为 `RuleServiceServer` 需要 system_server 上下文和持久化目录能力。

## 服务检索

目标应用通过 `getService("godmode")` 查询服务：

```java
public static IBinder getService(String name) {
    IBinder delegateService = checkService("clipboard");
    Parcel data = Parcel.obtain();
    Parcel reply = Parcel.obtain();
    data.writeInterfaceToken(DESCRIPTOR);
    data.writeString(name);
    delegateService.transact(TRANSACTION_getService, data, reply, 0);
    reply.readException();
    return reply.readStrongBinder();
}
```

system_server 侧处理：

```java
private static boolean handleGetServiceTransaction(
        @NonNull Parcel data, @NonNull Parcel reply) throws RemoteException {
    data.enforceInterface(DESCRIPTOR);
    String name = data.readString();
    reply.writeNoException();
    IBinder binder = getServiceInternal(name);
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

源码中仍保留 `BinderDelegateService`、`createClipboardServiceDelegate()`、`cacheLateWrappedClipboard()` 等旧路径兼容结构，但当前 `initForSystemServer()` 的实际主流程是安装 clipboard 私有事务 Hook。

## 错误处理与边界

| 边界情况 | 处理方式 |
|----------|----------|
| 非 system_server 初始化 | 记录 warning 并返回 |
| 重复初始化 | `AtomicBoolean.compareAndSet` 保证只安装一次 |
| 找不到 `IClipboard$Stub` 或 Hook 失败 | 捕获异常并记录 error |
| 私有事务 `reply == null` | 不处理，交回原始逻辑 |
| 服务未注册 | 返回 null Binder |
| 服务创建失败 | 记录 error，跳过该服务 |
| 无法获取系统 Context | `flushRegisteredServices()` 记录 error 并返回 |
| 客户端无法访问 clipboard Binder | `getService()` 返回 null |

XServiceManager 的设计优先保证系统稳定性：桥接失败时让 GodModePro 的 IPC 不可用，而不是影响系统剪贴板或其他系统服务。

## 日志接入

XServiceManager 默认使用内部日志委托。GodModePro 在 `HookLauncher.bootstrapSystemService()` 中调用 `setLogDelegate()`，将日志转发到统一 `Logger`：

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

- `logcat -s XServiceManager:D HookLauncher:D RuleServiceServer:I`
- system_server 文件日志：`/data/misc/godmode/godmodepro-system_server.log`
- 成功安装桥接时会出现类似 `clipboard transaction bridge installed` 的日志。
