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
            if ("addService".equals(methodName) && DELEGATE_SERVICE.equals(args[0])) {
                // ... 包装 clipboard 为 BinderDelegateService
                initializeRegisteredServices(systemContext);
            }
            try {
                return method.invoke(serviceManager, args);
            } catch (InvocationTargetException e) {
                Throwable cause = e.getCause();
                // 部分 ROM（MIUI/HyperOS）SELinux 拒绝某些 IServiceManager 方法，
                // 按返回类型安全降级，避免异常传播导致调用方崩溃
                if (cause instanceof SecurityException) {
                    Class<?> retType = method.getReturnType();
                    if (retType == boolean.class) return Boolean.FALSE;
                    if (!retType.isPrimitive()) return null;
                }
                throw cause;
            }
        });
}
```

关键拦截逻辑：当系统调用 `addService("clipboard", clipboardBinder)` 时，代理将原始的 clipboard Binder 包装进 `BinderDelegateService`，同时创建 `XServiceManagerService` 实例。此后系统注册的 clipboard 服务实际上是 `BinderDelegateService`，而原始 clipboard 功能被保留。这是整个框架的"寄生"点。

**异常安全**：代理是全拦截（所有 IServiceManager 方法都经过这个 handler），在 MIUI/HyperOS 上 `isDeclared` 等方法的 Binder 事务可能被 SELinux 拒绝。捕获 `SecurityException` 后按返回类型安全降级：`boolean` → `false`、引用类型 → `null`，避免传播异常导致调用方类初始化崩溃。

### 第三步：installServiceManagerDelegate()

反射替换 `ServiceManager.sServiceManager` 字段：

```java
private static void installServiceManagerDelegate(Object delegate) {
    ServiceManagerReflection.S_SERVICE_MANAGER_FIELD.set(null, delegate);
}
```

此后所有通过 `ServiceManager.checkService()` / `getService()` 获取服务的调用都会经过这个代理。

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
| bits 8-15  | `S` | 0x4D |
| bits 0-7   | `M` | 0x53 |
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
| `registerService()` | 延迟创建时可获得系统 Context | 依赖 clipboard 初始化时机 | 需文件 IO、依赖其他系统服务 |

## 延迟包装机制 (Late Wrapping)

存在一个竞态条件：当 `installServiceManagerDelegate()` 成功替换了 `sServiceManager` 字段时，系统可能**已经**注册了 clipboard 服务（通过旧的 IServiceManager 实例）。此时代理从未收到过 `addService("clipboard")` 调用，`BinderDelegateService` 没有被创建。

`performLateWrappingIfNeeded()` 解决了这个竞态条件：

```java
private static void performLateWrappingIfNeeded() {
    IBinder existingClipboard = checkService(DELEGATE_SERVICE);
    if (existingClipboard != null) {
        // clipboard 已经在代理安装前由系统注册了
        // 需要重新 addService 触发代理拦截
        addServiceToSM(DELEGATE_SERVICE, existingClipboard);
    }
}
```

流程：

1. 通过 `checkService("clipboard")` 检测 clipboard 是否已存在
2. 如果存在（非 null），调用 `addServiceToSM()` 再次注册 clipboard
3. 这次注册会经过刚安装的代理，代理拦截到 `addService("clipboard", existingClipboard)`，创建 `BinderDelegateService` 并包装
4. 系统 ServiceManager 中 clipboard 对应的 Binder 被更新为 `BinderDelegateService`，所有后续 clipboard 调用被双路路由处理

这种"先安装代理，再触发重新注册"的策略解决了 Android 系统启动时序的不确定性。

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
| 延迟包装失败 | catch Exception，sLog.e，不影响已正常注册的服务 |
| clipboard 已被其他模块修改 | 自动检测现有 clipboard 并触发 Late Wrapping |
| /proc/pid/cmdline 不可读 | catch IOException，返回 false |
| 代理委托时 SELinux 拒接 Binder 事务（SecurityException） | boolean 返回 false，引用类型返回 null，基本类型继续传播 |

## 日志接入

XServiceManager 默认使用 `android.util.Log` 直调（AOSP 兼容）。宿主模块可通过 `XServiceManager.setLogDelegate()` 将日志桥接到自有日志系统：

```java
public interface LogDelegate {
    void v(String tag, String msg);
    void d(String tag, String msg);
    void i(String tag, String msg);
    void w(String tag, String msg);
    void e(String tag, String msg);
}
```

GodModePro 在 `HookLauncher.bootstrapSystemService()` 中注入 `Logger` 实现，使 XServiceManager 的日志同时写入 logcat（tag: `XServiceManager`）和 `godmodepro.log` 文件。
