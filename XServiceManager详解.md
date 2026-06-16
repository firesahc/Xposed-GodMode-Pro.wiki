## 概述

XServiceManager 是 GodModePro 的核心基础设施，它绕过了 Android 5.0 之后 SELinux 对 `ServiceManager.addService()` 的强制策略限制。无需修改 `sepolicy`，XServiceManager 即可在 `system_server` 进程中注册自定义 Binder 服务，使其对所有用户应用可见。

实现方式：劫持系统 clipboard 服务，通过动态代理（`java.lang.reflect.Proxy`）替换 `IServiceManager`，实现向 `system_server` 添加自定义服务。

```
Android 5.0+ 后 SELinux 强制策略禁止直接 addService
          │
          ▼
XServiceManager 劫持系统 "clipboard" 服务
          │
          ▼
通过动态代理 (java.lang.reflect.Proxy) 替换 IServiceManager
          │
          ▼
拦截 addService("clipboard", ...) 调用
          │
          ▼
将原始 clipboard Binder 包装为 BinderDelegateService
          │
          ▼
自定义服务路由通过 XServiceManagerService 处理
```

## 工作原理

```
┌─────────────────────────────────────────────────────────────────┐
│                      第三方 App 进程                             │
│  XServiceManager.getService("godmode")                          │
│         │                                                       │
│         ▼                                                       │
│  android.os.ServiceManager.checkService("clipboard")            │
│         │                                                       │
│         ▼                                                       │
│  Binder 代理链: 系统 IServiceManager 代理 → checkService()      │
│         │                                                       │
│         ▼                                                       │
│  IBinder.transact(0x5F584D53, data, reply, 0)                  │
└─────────────────┬───────────────────────────────────────────────┘
                  │ IPC 跨进程
                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    system_server 进程                            │
│                                                                  │
│  ServiceManager (系统)                                           │
│    └─ "clipboard" → BinderDelegateService                      │
│                       ├─ systemService: 原始 ClipboardService   │
│                       └─ customService: XServiceManagerService  │
│                            │                                    │
│                            ▼                                    │
│                     onTransact(code)                            │
│                       │ code == 0x5F584D53?                     │
│                       ├─ YES → customService.transact()         │
│                       │          └─ sCache.get(name) → IBinder  │
│                       └─ NO  → systemService.transact()         │
│                                  └─ 原始 clipboard 功能正常      │
│                                                                  │
│  sCache 映射表:                                                  │
│    "godmode"  → RuleServiceServer                                │
│    "simple"   → SimpleService                                    │
│    ...                                                           │
└─────────────────────────────────────────────────────────────────┘
```

## 核心类

| 类 | 职责 |
|----|------|
| `XServiceManager` | 主入口：`initForSystemServer` / `addService` / `registerService` / `getService` |
| `XServiceManager.LogDelegate` | 日志委托接口，允许宿主模块将 XSM 日志接入自有日志系统 |
| `BinderDelegateService` | 代理 Binder，分流系统服务请求和自定义服务请求 |
| `XServiceManagerService` | 自定义服务路由处理器，通过 magic transaction code 分发 |
| `ServiceFetcher<T>` | 延迟创建服务的工厂接口 |

## ServiceManagerReflection 静态内部类

`ServiceManagerReflection` 是一个静态内部类，在类加载阶段通过 `static` 初始化块一次性缓存 4 个关键反射句柄：

| 反射目标 | 字段/方法名 | 类型 | 用途 |
|---------|------------|------|------|
| `android.os.ServiceManager` | `SERVICE_MANAGER_CLASS` | `Class<?>` | 持有 ServiceManager 类引用 |
| `ServiceManager.checkService()` | `CHECK_SERVICE_METHOD` | `Method` | 查询已注册服务，不抛异常 |
| `ServiceManager.addService()` | `ADD_SERVICE_METHOD` | `Method` | 向系统注册服务 |
| `ServiceManager.sServiceManager` | `S_SERVICE_MANAGER_FIELD` | `Field` | IServiceManager 单例字段，关键替换点 |

这四个句柄通过 `Class.forName()` 和 `getDeclaredField()` 获得，并在静态初始化器中调用了 `setAccessible(true)`。任何反射失败都会抛出 `ExceptionInInitializerError`，导致 JVM 类加载失败 —— 这是一种 fail-fast 设计，确保框架在不可用的系统上根本不会启动。

## initForSystemServer() 三步流程

`initForSystemServer()` 是整个框架的入口，由 Xposed 模块在 `system_server` 进程初始化时调用。

### 第一步：getServiceManagerProxy()

反射获取系统 `IServiceManager` 单例：

```java
private static Object getServiceManagerProxy() {
    Class<?> serviceManagerClass = getServiceManagerClass();
    Method getIServiceManagerMethod =
        serviceManagerClass.getDeclaredMethod("getIServiceManager");
    getIServiceManagerMethod.setAccessible(true);
    return getIServiceManagerMethod.invoke(null);
}
```

`ServiceManager.getIServiceManager()` 是 hide API，返回系统全局唯一的 `IServiceManager` 单例（`ServiceManagerProxy` 实例），负责所有 `addService` / `checkService` 等底层 IPC 调用。

### 第二步：createClipboardServiceDelegate()

创建动态代理，拦截 `addService("clipboard")`，其他方法委托回原始 IServiceManager：

```java
private static Object createClipboardServiceDelegate(Object serviceManager) {
    Class<?> IServiceManagerClass = sServiceManagerField.getType();
    return Proxy.newProxyInstance(
        IServiceManagerClass.getClassLoader(),
        new Class[]{IServiceManagerClass},
        (proxy, method, args) -> {
            final String methodName = method.getName();
            // 1. addService("clipboard") 拦截：包装 clipboard 为 BinderDelegateService
            if ("addService".equals(methodName) && DELEGATE_SERVICE.equals(args[0])) {
                IBinder clipboard = (IBinder) args[1];
                sWrappedClipboard = new BinderDelegateService(clipboard,
                        new XServiceManagerService());
                initializeRegisteredServices(systemContext);
            }
            // 2. checkService("clipboard") 拦截：优先返回本地缓存的包装实例
            if ("checkService".equals(methodName) && args.length > 0
                    && DELEGATE_SERVICE.equals(args[0])) {
                IBinder real = sWrappedClipboard;
                if (real != null) {
                    sLog.d(TAG, "checkService clipboard hit cached wrapped instance");
                    return real;
                }
            }
            try {
                return method.invoke(serviceManager, args);
            } catch (InvocationTargetException e) {
                Throwable cause = e.getCause();
                if (cause instanceof SecurityException) {
                    Class<?> retType = method.getReturnType();
                    sLog.w(TAG, "proxy call " + method.getName()
                            + " denied by SELinux, returning safe default for "
                            + retType.getSimpleName());
                    if (retType == boolean.class) return Boolean.FALSE;
                    if (retType == void.class) return null;
                    if (!retType.isPrimitive()) return null;
                }
                sLog.w(TAG, "proxy call " + method.getName() + " failed", cause);
                throw cause;
            }
        });
}
```

**addService 拦截**：当系统调用 `addService("clipboard", clipboardBinder)` 时，代理将原始的 clipboard Binder 包装进 `BinderDelegateService`，同时创建 `XServiceManagerService` 实例。此后系统注册的 clipboard 服务实际上是 `BinderDelegateService`，而原始 clipboard 功能被保留。这是整个框架的"寄生"点。

**checkService 拦截**：当客户端调用 `checkService("clipboard")` 时，代理优先返回本地缓存的 `sWrappedClipboard`。绕过 SELinux 对 `addService` 的拒绝，确保即使 `addService` 拦截从未触发（clipboard 在代理安装前已注册），`getService("clipboard")` 仍能获取到包装后的 BinderDelegateService。

**异常安全**：代理是全拦截（所有 IServiceManager 方法都经过这个 handler），在 MIUI/HyperOS 上 `isDeclared` 等方法的 Binder 事务可能被 SELinux 拒绝。捕获 `SecurityException` 后按返回类型安全降级：`boolean` → `false`、`void` → `null`、引用类型 → `null`，避免传播异常导致调用方类初始化崩溃。同时输出 warning 日志标记被拒绝的方法名。

### 第三步：installServiceManagerDelegate()

反射替换 `ServiceManager.sServiceManager` 字段：

```java
private static void installServiceManagerDelegate(Object delegate) {
    ServiceManagerReflection.S_SERVICE_MANAGER_FIELD.set(null, delegate);
}
```

此后所有通过 `ServiceManager.checkService()` / `getService()` 获取服务的调用都会经过这个代理。

### 第四步：cacheLateWrappedClipboard()

```java
private static void cacheLateWrappedClipboard() {
    try {
        IBinder realClipboard = (IBinder) ServiceManagerReflection.CHECK_SERVICE_METHOD
                .invoke(null, DELEGATE_SERVICE);
        if (realClipboard != null && sWrappedClipboard == null) {
            sWrappedClipboard = new BinderDelegateService(realClipboard,
                    new XServiceManagerService());
            sLog.i(TAG, "late wrapped clipboard cached for checkService intercept");
        }
    } catch (Exception e) {
        sLog.w(TAG, "late wrap clipboard cache failed", e);
    }
}
```

在代理安装后立即执行，主动检查 clipboard 是否已在系统 ServiceManager 中注册。
如果已存在（`installServiceManagerDelegate` 时机晚于 clipboard 注册），则手动创建 `BinderDelegateService` 并缓存到 `sWrappedClipboard`。确保后续 `checkService("clipboard")` 拦截即使在没有触发过 `addService` handler 的情况下也能返回包装实例。

此方法解决了 `addService` 拦截的竞态条件，代替了旧的 `performLateWrappingIfNeeded()` + `addServiceToSM()` 方案。新方案不再尝试通过 `addService` 重新注册 clipboard（SELinux 可能拒绝），而是单纯在本地缓存包装实例，通过 `checkService` 拦截返回。

### initForSystemServer 完整流程

```
getServiceManagerProxy()        — 反射获取 IServiceManager 单例
        │
        ▼
createClipboardServiceDelegate() — 创建动态代理，拦截 addService/checkService
        │
        ▼
installServiceManagerDelegate()  — 反射替换 sServiceManager 字段
        │
        ▼
cacheLateWrappedClipboard()     — 主动检查 clipboard 并缓存包装实例
```

## BinderDelegateService 双路路由架构

```java
private static final class BinderDelegateService extends Binder {
    private final IBinder systemService;   // 原始 clipboard 服务
    private final IBinder customService;   // XServiceManagerService

    @Override
    protected boolean onTransact(int code, @NonNull Parcel data,
            @Nullable Parcel reply, int flags) throws RemoteException {
        if (code == TRANSACTION_getService) {
            return customService.transact(code, data, reply, flags);
        }
        return systemService.transact(code, data, reply, flags);
    }
}
```

- **systemService**: 原始 clipboard 服务的 IBinder，保证系统 clipboard 功能完全不受影响
- **customService**: `XServiceManagerService` 实例，负责处理自定义服务的查询

`onTransact()` 根据事务码决定路由方向。事务码匹配魔法码 `0x5F584D53` 时转发给 `customService`，否则全部透传给 `systemService`。自定义服务的 IPC 通信完全寄生在系统 clipboard 服务的 Binder 句柄上，无需在 `ServiceManager` 中注册新的服务名。

## 魔法事务码

```java
private static final int TRANSACTION_getService =
    ('_' << 24) | ('X' << 16) | ('S' << 8) | 'M';
```

逐字节展开：

| 字节位置 | 字符 | 十六进制 |
|---------|------|---------|
| bits 24-31 | `_` | 0x5F |
| bits 16-23 | `X` | 0x58 |
| bits 8-15  | `S` | 0x53 |
| bits 0-7   | `M` | 0x4D |
| **合并值** | | **0x5F584D53** |

选用 `_XSM`（下划线 + XServiceManager 首字母缩写）作为魔法码，其值落在 `0x5F000000`-`0x5FFFFFFF` 区间。Android Binder 驱动为 `FIRST_CALL_TRANSACTION`（`0x00000001`）到 `LAST_CALL_TRANSACTION`（`0x00FFFFFF`）范围内的普通事务码预留了低 24 位。魔法码使用第 24-31 位确保绝不会与 Android 系统或应用的 Binder 事务码冲突。

## 两种服务注册模式

### 立即模式：addService()

```java
public static void addService(String name, IBinder service) {
    if (!isSystemServerProcess()) return;  // 静默忽略
    sCache.put(name, service);
}
```

服务实例立即存入 `sCache`（`HashMap<String, IBinder>`），立即可用。适用于不依赖 `Context` 或系统服务的纯逻辑服务。

### 延迟模式：registerService()

```java
public static <T extends Binder> void registerService(String name,
        ServiceFetcher<T> serviceFetcher) {
    if (!isSystemServerProcess()) return;
    SERVICE_FETCHERS.put(name, serviceFetcher);
}
```

服务工厂（`ServiceFetcher`）先存入 `SERVICE_FETCHERS` 延迟注册表。等到 clipboard 服务被拦截的时机，才在 `initializeRegisteredServices()` 中统一传入系统 `Context` 创建：

```java
private static void initializeRegisteredServices(Context ctx) {
    for (Map.Entry<String, ServiceFetcher<?>> entry : SERVICE_FETCHERS.entrySet()) {
        Binder service = entry.getValue().createService(ctx);
        addService(name, service);
    }
}
```

### 模式对比

| 模式 | 优势 | 劣势 | 适用场景 |
|------|------|------|---------|
| `addService()` | 立即可用，不依赖初始化时机 | 需自行获取系统 Context | 纯计算服务、无状态服务 |
| `registerService()` | 延迟创建时可获得系统 Context | 依赖 flushRegisteredServices 触发 | 需文件 IO、依赖其他系统服务 |

### 延迟服务触发：flushRegisteredServices()

`registerService()` 注册的延迟服务需要合适时机触发创建。旧的实现仅在 proxy 拦截到 `addService("clipboard")` 时才调用 `initializeRegisteredServices()`，存在竞态：如果 clipboard 在 proxy 安装前已注册，延迟服务永不创建。

```java
public static void flushRegisteredServices() {
    if (!isSystemServerProcess()) {
        sLog.w(TAG, "flushRegisteredServices ignored — not system_server");
        return;
    }
    Context ctx = getSystemContext();
    if (ctx == null) {
        sLog.e(TAG, "flushRegisteredServices: cannot get system context");
        return;
    }
    initializeRegisteredServices(ctx);
    sLog.i(TAG, "flushRegisteredServices done, cached services: " + sCache.size());
}
```

**调用时机**：宿主模块在 `initForSystemServer()` + `registerService()` 全部完成后主动调用一次。例如 GodModePro 的 `HookLauncher.bootstrapSystemService()`：

```java
XServiceManager.initForSystemServer();
XServiceManager.registerService("godmode",
        (XServiceManager.ServiceFetcher<Binder>) RuleServiceServer::new);
XServiceManager.flushRegisteredServices();  // 主动触发延迟服务创建
```

**幂等性**：`initializeRegisteredServices()` 已改为幂等实现，跳过 `sCache` 中已存在的服务。因此 `flushRegisteredServices()` 可安全多次调用，proxy handler 中保留的 `initializeRegisteredServices` 调用作为 fallback 也不会导致重复创建。

## Clipboard 包装时机：双保险策略

`BinderDelegateService` 的创建时机存在一个竞态条件：当 `installServiceManagerDelegate()` 成功替换了 `sServiceManager` 字段时，系统可能**已经**注册了 clipboard 服务（通过旧的 IServiceManager 实例）。此时代理从未收到过 `addService("clipboard")` 调用，`sWrappedClipboard` 保持 null。

XServiceManager 采用双重保障解决此问题：

### 保险一：addService 拦截

当系统**在代理安装之后**调用 `addService("clipboard", clipboardBinder)` 时，代理拦截并创建 `BinderDelegateService`，将 `sWrappedClipboard` 赋值为包装实例。这是最理想的路径。

### 保险二：cacheLateWrappedClipboard (主动缓存)

当系统**在代理安装之前**已完成 clipboard 注册时，`addService` 拦截不会触发。`cacheLateWrappedClipboard()` 在代理安装后立即执行，通过反射直接查询当前 clipboard 服务。如果已存在，手动创建 `BinderDelegateService` 并缓存。

### 保险三：checkService 拦截 (惰性返回)

即使前两道保险的时机都错过（极低概率），当客户端调用 `checkService("clipboard")` 时，代理会检查 `sWrappedClipboard`。如果非 null 则返回缓存包装实例。此机制同时解决了 SELinux 对 `addService` 的拒绝问题：在一些严格 SELinux 策略的 ROM 上（如 MIUI/HyperOS），`addService(void)` 被拒绝会抛 `SecurityException`。新方案不再需要 `addServiceToSM()` 重新注册 clipboard，完全绕过 SELinux 限制。

### 三种路径对比

| 路径 | 触发时机 | 依赖条件 |
|------|---------|---------|
| addService 拦截 | 代理安装后，系统注册 clipboard 时 | SELinux 未拒绝 addService |
| cacheLateWrappedClipboard | 代理安装后立即执行 | clipboard 已存在即可 |
| checkService 拦截 | 客户端首次查询 clipboard 时 | sWrappedClipboard 已被填充 |

## 进程验证

```java
private static boolean isSystemServerProcess() {
    if (Process.myUid() != Process.SYSTEM_UID) return false;
    try (BufferedReader r = new BufferedReader(
            new FileReader(String.format("/proc/%d/cmdline", Process.myPid())))) {
        String processName = r.readLine().replace("\0", "").trim();
        return "system_server".equals(processName);
    } catch (IOException ignored) { }
    return false;
}
```

两层校验确保安全性：

1. **UID 校验**: `Process.myUid() != Process.SYSTEM_UID`（1000）。非 system UID 的进程直接拒绝，防止普通应用调用 `addService`
2. **进程名校验**: 读取 `/proc/self/cmdline` 确认实际进程名是 `system_server`。防止 `android:sharedUserId="android.uid.system"` 的系统应用冒充

所有公开方法（`addService`、`registerService`、`getService`）在操作前都会调用 `isSystemServerProcess()`，非 `system_server` 进程的调用被静默忽略并记录 warning 日志。

## 服务检索流程

```
用户进程                          system_server
────────                        ─────────────────
getService("godmode")
  │
  ▼
checkService("clipboard") ──────► ServiceManager
  │                                │
  │                                ▼
  │                            返回 BinderDelegateService
  │                                │
  ◄────────────────────────────────┘
  │
  ▼
Parcel.obtain()
_data.writeInterfaceToken(DESCRIPTOR)
_data.writeString("godmode")
  │
  ▼
binder.transact(0x5F584D53,       BinderDelegateService.onTransact()
  _data, _reply, 0)                 │ code == 0x5F584D53?
  │                                 ├─ YES → XServiceManagerService
  │                                 │          .onTransact()
  │                                 │           ├─ enforceInterface()
  │                                 │           ├─ name = data.readString()
  │                                 │           ├─ binder = sCache.get(name)
  │                                 │           └─ reply.writeStrongBinder(binder)
  │                                 └─ NO  → systemService.transact()
  │                                            (clipboard 原始路径)
  ▼
_reply.readException()
return _reply.readStrongBinder()
```

`getServiceInterface()` 在此基础上增加了反射解析，通过 `Class.forName(descriptor + "$Stub")` 调用 `Stub.asInterface()` 自动获得类型安全的服务接口。

## 错误处理与边界情况

XServiceManager 采用"静默失败"的设计哲学，优先保证系统稳定性：

| 边界情况 | 处理方式 |
|---------|---------|
| 非 system_server 进程调用 | 静默返回，sLog.w |
| 重复初始化 | `AtomicBoolean.compareAndSet` 幂等保护，第二次无操作 |
| 反射失败 | `ExceptionInInitializerError`，JVM 类加载失败 |
| `getService()` Parcel 异常 | catch Exception，返回 null |
| `getServiceInterface()` 找不到 Stub 类 | catch Exception，返回 null |
| 服务未注册 | `sCache.get()` 返回 null，reply 中写入 null Binder |
| 服务创建失败 | catch Exception，sLog.e，跳过该服务 |
| cacheLateWrappedClipboard 失败 | catch Exception，sLog.w，不影响已正常注册的服务 |
| flushRegisteredServices 无法获取 Context | sLog.e，return（延迟服务不会在此次创建） |
| /proc/pid/cmdline 不可读 | catch IOException，返回 false |
| 代理委托时 SELinux 拒接 Binder 事务（SecurityException） | boolean → false，void → null，引用类型 → null，基本类型继续传播，sLog.w |

## 日志接入

XServiceManager 默认使用 `android.util.Log` 直调（AOSP 兼容）。宿主模块可通过 `XServiceManager.setLogDelegate()` 将日志桥接到自有日志系统：

```java
public interface LogDelegate {
    void d(String tag, String msg);
    void i(String tag, String msg);
    void w(String tag, String msg);
    void w(String tag, String msg, Throwable tr);
    void e(String tag, String msg);
    void e(String tag, String msg, Throwable tr);
}
```

与旧版相比：
- **移除** `v()`（verbose 级别极少使用）
- **新增** `w(String, String, Throwable)` 和 `e(String, String, Throwable)` 重载，支持传入异常对象
- **新增** `e(String, String)` 2 参数重载，便于无需异常时的错误日志

GodModePro 在 `HookLauncher.bootstrapSystemService()` 中注入 `Logger` 实现，使 XServiceManager 的日志同时写入 logcat（tag: `XServiceManager`）和 `godmodepro.log` 文件。注入代码：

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

### IPC 诊断日志全链路（15 个检查点）

| 检查点 | 日志位置 | 日志内容 | 诊断意义 |
|--------|---------|---------|---------|
| 1 | `HookLauncher.handleLoadPackage("android")` | `handleLoadPackage skipped — isFirstApplication=false` | 确认 LSPosed 是否触发了 `system_server` 初始化 |
| 2 | `XServiceManager.initForSystemServer()` | `inject success` | 确认 IServiceManager 代理安装成功 |
| 3 | `XServiceManager.cacheLateWrappedClipboard()` | `late wrapped clipboard cached` | 确认 clipboard 主动缓存成功 |
| 4 | `XServiceManager proxy checkService` | `checkService clipboard hit` | 确认 checkService 拦截命中缓存 |
| 5 | `XServiceManager.flushRegisteredServices()` | `flushRegisteredServices done` | 确认延迟服务已创建 |
| 6 | `RuleServiceClient.getDefault()` | `connected to godmode service` | 确认客户端成功连接服务 |
| 7 | `RuleServiceClient.getDefault()` | `godmode service is null` | 诊断代理未安装或服务未创建 |

过滤命令：`adb logcat -s XServiceManager:D HookLauncher:I RuleServiceClient:I`
