# Xposed 注入详解

> **版本与权威性：** 本页反映当前主线 **v6.11.0** 的注入层。旧版 v6.8.0 为事后总结，现行规范以主仓库 [`docs/`](https://github.com/firesahc/Xposed-GodMode-Pro/tree/main/docs)（[`6.10 IPC 合同`](https://github.com/firesahc/Xposed-GodMode-Pro/blob/main/docs/6.10-ipc-authority.md)）为准。

## 概述

v6.11.0 的注入层仍是连接 Xposed Framework 与业务逻辑的桥梁，但在 6.10 合同硬切后新增两条 guard：① `AppInjector` 在 `ServiceConnection.awaitReady` 握手失败时 **不安装任何业务 Hook**（避免半初始化）；② `HookRegistry` 对三类核心 Hook 采用 **分装独立安装**，ROM 缺一不影响其余。入口类 `ModuleBootstrap`（`com.kaisar.xposed.godmode.inject`）同时实现 `IXposedHookZygoteInit` 与 `IXposedHookLoadPackage`。

## 入口声明

`xposed_init` 配置文件声明入口点：

```
com.kaisar.xposed.godmode.inject.ModuleBootstrap
```

ModuleBootstrap 实现两个接口：

| 接口 | 阶段 | 职责 |
|------|------|------|
| `IXposedHookZygoteInit` | Zygote 初始化 | 准备模块资源 |
| `IXposedHookLoadPackage` | 应用加载 | 包名分流，执行注入 |

## initZygote 阶段

在 Zygote 进程初始化时，`initZygote()` 完成模块资源的初始化：

```java
public void initZygote(StartupParam startupParam) {
    // 通过反射创建 Resources 实例，替代已废弃的 XModuleResources
    Resources moduleRes = null;
    try {
        AssetManager am = AssetManager.class.getDeclaredConstructor().newInstance();
        Method addAssetPath = AssetManager.class.getDeclaredMethod("addAssetPath", String.class);
        addAssetPath.invoke(am, startupParam.modulePath);
        moduleRes = new Resources(am, null, null);
    } catch (Exception e) {
        Logger.e(TAG, "[ModuleBootstrap] Failed to create module Resources via reflection", e);
    }
    ModuleResources.init(startupParam.modulePath, moduleRes);
}
```

`ModuleResources.init()` 内部将模块路径和 `Resources` 实例存入 `GmResources` 静态字段。后续在 `AppInjector.inject()` 的 `hookActivityOnCreate` 阶段，通过 `ModuleResources.injectInto(activity.getResources())` 反射调用 `AssetManager.addAssetPath()`，将 GodModePro 的 APK 路径注入目标应用的 AssetManager，使目标进程能加载 GodModePro 的布局和字符串资源（用于显示编辑面板）。

> **注意**：旧实现使用 Xposed 框架提供的 `XModuleResources.createInstance()`。该 API 在 Xposed API 89 中被标记为已废弃，因此改为纯反射方案——通过 `AssetManager.class.getDeclaredConstructor().newInstance()` 创建 AssetManager 实例，再反射调用 `addAssetPath()` 添加模块 APK 路径。

## handleLoadPackage 分流

```
ModuleBootstrap.handleLoadPackage(lpparam)
  │
  ├─ 包名 == "android" & !isFirstApplication
  │   └─ 输出跳过日志（区分"未激活"与"初始化被跳过"）
  │
  ├─ 包名 == "android" & isFirstApplication (system_server)
  │   └─ ServiceBootstrapper.bootstrap()          // 原 bootstrapSystemService()
  │       ├─ XServiceManager.setLogDelegate()    — 桥接日志
  │       ├─ XServiceManager.initForSystemServer()  ← 返回 boolean
  │       │   ├─ 成功 → 继续
  │       │   └─ 失败 → Logger.e 输出 XServiceManager.getLastError()
  │       ├─ XServiceManager.registerService("godmode", RuleServiceServer::new)
  │       │   └─ 注册延迟服务到 SERVICE_FETCHERS
  │       └─ XServiceManager.flushRegisteredServices()  — 主动触发延迟服务创建
  │           └─ "godmode" 服务创建并加入 sCache
  │
  └─ 普通应用
      └─ AppInjector.inject(lpp, packageName)     // 原 injectIntoTargetApp()
          ├─ LogBridge/ ServiceConnection 握手
          ├─ HookRegistry.registerAll()            // 原 registerHooks()
          ├─ 装配门面（gate/Port/Coordinator/选图口）
          ├─ EventBus 注册订阅者
          └─ ObserverCenter.addObserver()
```

### "android" 包 → ServiceBootstrapper.bootstrap()

当加载的包名为 `"android"` 时，说明当前进程是 `system_server`。首先检查 `isFirstApplication` 标志：如果为 `false`（LSPosed 可能跳过初始化），输出明确警告日志区分"未激活"与"初始化被跳过"两种场景。仅当 `isFirstApplication == true` 时才执行注入：

1. **设置日志委托**：`XServiceManager.setLogDelegate()` 将 XServiceManager 的日志桥接到 `Logger` 系统，同时写入 logcat 和 `godmodepro.log`
2. **安装 clipboard 私有事务桥**：`XServiceManager.initForSystemServer()` 在 `system_server` 中 Hook `IClipboard.Stub.onTransact()`，仅处理 XServiceManager 私有事务码（`TRANSACTION_ping` / `TRANSACTION_getService` / `TRANSACTION_getStatus`），普通剪贴板事务继续交给系统原始实现。**返回 `boolean`**，若桥接安装失败（如 `system_server` 中找不到目标类或 Hook 失败），通过 `Logger.e` 输出 `XServiceManager.getLastError()` 到日志，便于排查模块未生效原因
3. **注册延迟服务**：`XServiceManager.registerService("godmode", RuleServiceServer::new)` 向 XServiceManager 注册 GodModePro 服务工厂，存入 `SERVICE_FETCHERS` 延迟注册表
4. **主动触发创建**：`XServiceManager.flushRegisteredServices()` 立即获取系统 `Context` 并调用 `initializeRegisteredServices()` 创建所有延迟服务。解决旧方案中 clipboard 已注册导致延迟服务永不创建的竞态问题
5. `RuleServiceServer` 在 SystemServer 进程中运行，负责规则持久化、观察者管理和编辑模式状态管理

### 普通应用 → AppInjector.inject()

对于非系统应用，执行完整的四步注入流程。

注入前会先检查进程名与阻断列表（`BlockListChecker`），只有 `processName == packageName` 的主进程才进入注入。6.10 额外要求先完成 IPC 握手，失败直接返回，不安装任何副作用 Hook。

## AppInjector.inject() 注入流程（v6.11 门面）

```java
// AppInjector.inject() 实际代码（app/inject/AppInjector.java）
public void inject(LoadPackageParam lpp, String packageName) {
    LogBridge.getDefault().installProcessLogging(packageName); // 0. 日志 sink 先装
    if (!ServiceConnection.getDefault().awaitReady(2500L)) {   // 1. descriptor + fingerprint 硬切
        Logger.e(TAG, "IPC handshake failed; skip hooks for " + packageName
                + ", state=" + ServiceConnection.getDefault().getServiceState());
        return;                                    // ← 半初始化 guard
    }
    HookRegistry.HookInstallReport r = HookRegistry.registerAll(switchProp); // 2. 装物理 Hook
    if (!r.coreReady) {                           //    三项核心缺一 → 不装 runtime
        Logger.e(TAG, "lifecycle hooks unavailable; skip runtime for " + packageName);
        return;
    }
    assembleRepeatableGate();                      // 2.1 gate 装配
    assembleRecyclerBindingPort();                 // 2.2 Port + Coordinator 装配
    assembleImagePickPort();                       // 2.3 ActivityResultHook 装配给面板
    if (!registerRuleLifecycleManager(packageName)) { // 2.4 EventBus 注册
        return;
    }
    RuleManager.init(packageName);                // 3. Binder 主通道 + generation
    ServiceConnection.getDefault().addBinderDeathListener(
            () -> ModuleBootstrap.notifyEditModeChanged(false));
    ObserverCenter.getDefault().addObserver(packageName, // 4. IRuleObserver
            new ServiceObserver(callback));
}
```

| 步骤 | 方法 | 作用（6.11） |
|------|------|------|
| 0 | `LogBridge.getDefault().installProcessLogging()` | 为 `Logger` 与 `XServiceManager.LogDelegate` 装 durable sink，后续 `forwardLog` 走同一合同 |
| 1 | `ServiceConnection.getDefault().awaitReady(2500)` | 3 次重试拿 `IBinder` → 校验 descriptor → 校验 `ServiceIdentity{protocol,build,fingerprint}`，任一不一致进 `REBOOT_REQUIRED` 粘性 |
| 2 | `HookRegistry.registerAll()` | 注册物理 Hook；返回 `coreReady`（仅 `onCreate/onPostResume/onDestroy` 三项物理口径）；Recycler 三 Hook 分装，异常隔离 |
| 2.1-2.4 | `assembleRepeatableGate/assembleRecyclerBindingPort/assembleImagePickPort/registerRuleLifecycleManager` | gate 装配给 RLM 与 RAH；`RecyclerBindingCoordinator` + `RecyclerBindingSource` 经 Port 装配；`ActivityResultHook` 装配给属性面板；`EventBus` 按 Editor 先于 RLM 顺序注册 |
| 3 | `RuleManager.init()` | 绑定 `IRuleService` 获取首份 `SharedMemory` 快照，`ServiceObserver` 回调直达 `RuleManager.acceptServiceSnapshot` |
| 4 | `ObserverCenter.getDefault().addObserver()` | 注册 `IRuleObserver`，服务端回 `ObserverRegistrationParcel{editEnabled, editRevision, generation}` 对齐本地态 |

## 六大 Hook 详解

v6.8+ 将旧版 `LifecycleObserver`（曾兼任 XC_MethodHook 与 EventBus @Subscribe 双重角色）拆分为两个独立组件，实现注入层与编排层的职责分离：

| 旧类（已移除） | 新架构 |
|----------------|--------|
| LifecycleObserver | LifecycleHooks（注入层，纯 XC_MethodHook，发布事件）+ RuleLifecycleManager（编排层，@Subscribe，管理规则生命周期） |

### 1. LifecycleHooks — 生命周期 Hook 集合

`LifecycleHooks`（`inject/hooks/LifecycleHooks.java`）是注入层的 Activity 生命周期 Hook 集合，不再持有业务逻辑，仅负责将原始 Activity 回调转换为 EventBus 事件。包含两类 Hook：

#### ActivityCreateHook
拦截 `Activity.onCreate(Bundle)`，先 `ModuleResources.injectInto()` 注入模块资源，再发布 `ActivityLifecycleEvent(Type.CREATE)`；开关门控与 `DecorView.post` 延迟显示已迁移至 `EditorOrchestrator` 订阅侧。

#### LifecycleHooks 主体（XC_MethodHook）
拦截 `onPostResume` / `onDestroy`，通过 EventBus 发布 `orchestrator/event/ActivityLifecycleEvent`。其中 RESUME 以 `onPostResume` 为唯一发布源（`onResume` 通道已合并，不再单独安装）。应用级事件 DTO 位于 app 层 `orchestrator/event/`，engine 的 `event/` 包只提供通用 `EventBus` 与 `@Subscribe` 基础设施：

```java
public final class LifecycleHooks extends XC_MethodHook {
    private final EventBus mEventBus;

    @Override
    protected void afterHookedMethod(MethodHookParam param) {
        Activity activity = (Activity) param.thisObject;
        String methodName = param.method.getName();
        if ("onPostResume".equals(methodName)) {
            mEventBus.post(new ActivityLifecycleEvent(Type.RESUME, activity));
        } else if ("onDestroy".equals(methodName)) {
            mEventBus.post(new ActivityLifecycleEvent(Type.DESTROY, activity));
        }
    }
}
```

注入层只负责「通知」——事件消费与规则应用由编排层的 `RuleLifecycleManager` 完成。

### 2. RuleLifecycleManager — 规则生命周期管理器

`RuleLifecycleManager`（`orchestrator/RuleLifecycleManager.java`）是规则应用的生命周期中枢，通过 EventBus 的 `@Subscribe` 注解消费事件。同时实现 `RecyclerBindingPort` 端口接口，经 `RecyclerBindingSource` 薄适配器与 `RecyclerAdapterHook` 静态钩子解耦（不再实现旧 `Delegate` 直调）。

**职责：**

1. **订阅 `ActivityLifecycleEvent`** — RESUME 时注册 `OnGlobalLayoutListener` 并应用规则，DESTROY 时清理资源
2. **订阅 `RulesChangedEvent`** — 使用显式 `old/new` 快照做 `RuleDiff.compute()`（身份匹配 + 内容变更检测），只读事件快照，撤销旧规则、应用新规则
3. **实现 `RecyclerBindingPort`** — 提供 `invalidateMatcherCaches/getViewController/scheduleReapplyForActivities` 运行时回调；装配侧 `ensureInstalled/isItemBindingActive/invalidateActivity` 经持有的 Port 适配器转发

#### OnGlobalLayoutListener 注册与守护

`RuleLifecycleManager` 内部类 `OnLayoutChangeListener` 管理 `mActivities`（`WeakHashMap<Activity, OnLayoutChangeListener>`）确保 Activity 销毁后自动回收。

- **RESUME**：首次见到 Activity 时创建 `OnLayoutChangeListener`，注册 `OnGlobalLayoutListener`，调用 `decorView.post()` 在下一帧首次应用规则。同时创建 Activity 级 `ViewController`（缓存隔离）。安装 RecyclerView 钩子（幂等，只装一次）。
- **DESTROY**：移除 listener、清理 `ViewController` 的 Applier 缓存和 RecyclerView 收集缓存、取消防抖重应用。

#### 双层守卫机制（mApplying + mSelfTriggeredLayout）

与旧版 `LifecycleObserver` 机制一致——`OnLayoutChangeListener` 内部使用两个 `volatile boolean` 标志防止反馈循环：

| 守卫 | 作用域 | 拦截对象 | 复位时机 |
|------|--------|---------|---------|
| `mApplying`（同步） | 同一调用链 | 递归/重入 | `onComplete` 回调立即复位 |
| `mSelfTriggeredLayout`（异步） | 跨帧 | `requestLayout` 触发的下一轮 `onGlobalLayout` | 被拦截的那次 `onGlobalLayout` 回调中复位 |

#### 规则差异计算（onRulesChanged）

使用显式快照 + `engine` 层的 `RuleDiff.compute()`，只读事件自带的 `old/new`，快照替换由 `RuleManager` 发布后完成，本处不回读活引用、不做 `equals` 去重：

```
onRulesChanged(RulesChangedEvent event):
  1. 显式快照 — event.newSnapshot（缺失回退 legacy rules）与 event.oldSnapshot
     分别转 ActRules；new 为空直接返回
  2. RuleDiff.compute() 计算（slotKey 身份 + runtimeContentEquals 内容）：
     - toRevoke：旧规则中不在新规则内（或内容已变更）的规则
     - toApply：新规则中新增或内容已变更的规则；为空仅刷新门控
  3. 撤销旧规则 — 按 isModifyRule() 分离，必须在失效匹配缓存之前（revoke 依赖 applier baseline）
  4. 失效匹配定位缓存 + 应用新规则（只读快照）+ 防抖重应用（50ms 延迟）
```

#### 防抖重应用调度（50ms）

合并排程机制移除了固定 200ms 等待窗口，使用 50ms 延迟确保 RecyclerView 完成布局后再执行全树扫描。每个 Activity 独立排程队列，旧任务被新任务覆盖。

#### RecyclerView Hook 惰性安装（Port + Coordinator + RAH）

RecyclerView 的 Xposed Hook 按 Port/Coordinator/RAH 三层分工，同样使用惰性安装（首次 Activity RESUME 时经 Port 安装，全局幂等）：

- **`RecyclerAdapterHook`（RAH，纯拦截转译）**：只做 Xposed 拦截与宿主反射提取，把 `adapter/holder/itemView/viewType` 纯数据转交给 `RecyclerBindingCoordinator`，自身不存 token、不做匹配
- **`RecyclerBindingCoordinator`**：持有 token/epoch 存储与 repeatable 匹配应用逻辑（`onNotifyChanged/onBeforeBind/onAfterBind/onRecycled`），经 `RecyclerBindingPort` 回调运行时
- **`RecyclerBindingPort` / `RecyclerBindingSource`**：运行时回调三方法由 `RuleLifecycleManager` 实现，装配/诊断/清理三方法由 inject 侧薄适配器转发 RAH 静态方法，运行时不直调静态钩子

- **`notifyDataSetChanged`**：经 Coordinator 门控与规则预检后清匹配缓存并调度防抖重应用
- **`bindViewHolder(ViewHolder, int)`**：前钩记 token、后钩对当前 item 应用 repeatable 规则（快速路径），消除元素短暂闪烁
- **`onViewRecycled(ViewHolder)`**：View 回收时撤销所有已应用规则，防止缓存误命中导致规则逐步吞噬元素

关键设计点：

- **惰性安装**：在第一个 Activity RESUME 时尝试，而非在 `handleLoadPackage` 时
- **全局一次性**：内部幂等标志确保全局只安装一次 Hook
- **绑定快速路径**：应用规则后通过 `OnLayoutChangeListener.onRuleApplied()` 设置 `mSelfTriggeredLayout`，防止本次修改触发的 `onGlobalLayout` 回调引发不必要的全树扫描
- **静默降级**：如果目标应用未使用 RecyclerView/ListView，`findClass` 异常被捕获，不阻止其他功能

### 3. DebugHooks — 调试布局模式

采用策略模式处理不同 Android 版本的差异：

```
DebugHooks.install(switchProp)
  ├── Android < 10 (SDK < 29):
  │   └── LegacyHook: Hook SystemProperties.native_get_boolean("debug.layout") → return true
  ├── Android >= 10 (SDK >= 29):
  │   ├── ModernHook: Hook SystemProperties.native_get → 拦截 "debug.layout" → return "true"
  │   └── DisplayHook: Hook DisplayProperties.debug_layout() → return Optional.of(true)
  └── 抑制 GodModePro 自身覆盖层的调试绘制:
      ├── ViewGroup.onDebugDrawMargins → XC_MethodReplacement.DO_NOTHING
      ├── ViewGroup.onDebugDraw → TAG_GM_CMP 标记的 View 跳过绘制
      └── View.debugDrawFocus → TAG_GM_CMP 标记的 View 跳过绘制
```

三个 Hook 内部类（`LegacyHook`、`ModernHook`、`DisplayHook`）同时实现了 `Property.OnPropertyChangeListener<Boolean>`，当 `switchProp` 变化时设置 `volatile boolean mDebugLayout` 标志。Hook 回调的 `beforeHookedMethod` 中检查该标志决定是否拦截。

### 4. TouchHook — 触摸事件拦截

`InteractionHooks.TouchHook`（`inject/hooks/InteractionHooks.java`）Hook `View.dispatchTouchEvent(MotionEvent)`，将全局触摸事件转发给 `EditorOrchestrator.onTouchEvent()`。在编辑模式下，如果触控被处理（返回 `true`），则调用 `param.setResult(true)` 消费事件，阻止事件继续传递给目标应用。

```java
InteractionHooks.TouchHook touchHook = new InteractionHooks.TouchHook(sEditorOrchestrator);
switchProp.addOnPropertyChangeListener(sEditorOrchestrator);
XposedHelpers.findAndHookMethod(View.class, "dispatchTouchEvent", MotionEvent.class, touchHook);
```

### 5. KeyHook — 音量键控制

`InteractionHooks.KeyHook`（`inject/hooks/InteractionHooks.java`）Hook `Activity.dispatchKeyEvent(KeyEvent)`，在编辑模式下拦截音量键：

- 音量上/下键（`ACTION_UP` 事件）切换编辑面板的显示状态
- 在键盘选择模式下（`isKeySelecting()`），音量键的 `ACTION_DOWN` 事件驱动节点导航

```java
InteractionHooks.KeyHook keyHook = new InteractionHooks.KeyHook(sEditorOrchestrator);
XposedHelpers.findAndHookMethod(Activity.class, "dispatchKeyEvent", KeyEvent.class, keyHook);
```

## Property 响应式链

`Property<V>` 是 GodModePro 的轻量级响应式属性实现，基于 `AtomicReference` 保证线程安全的引用比较，驱动编辑模式的状态分发。

### 核心机制

```java
public final class Property<V> {
    private final AtomicReference<V> v = new AtomicReference<>();
    private final List<OnPropertyChangeListener<V>> listeners = new ArrayList<>();

    public void set(V v) {
        V old = this.v.getAndSet(v);
        if (old != v) {            // 引用比较，只有不同值才触发通知
            notifyPropertyHasChanged(v);
        }
    }
}
```

引用比较（`old != v`）而非 `equals()` 比较。对于 `Boolean` 这种装箱类型，由于 `Boolean.valueOf(boolean)` 有缓存，`false` 和 `true` 分别只有两个实例，所以引用比较等价于值比较。

### 通知链

`switchProp.set(enable)` 的调用路径（注意 `notifyEditModeChanged` 中先设置 `switchProp` 再调 `setDisplay()`，因为 `setDisplay()` 内部检查 `!mSwitchProp.get()` 守卫，若 `switchProp` 未先更新则工具栏无法显示）：

```
ModuleBootstrap.notifyEditModeChanged(true)
  ├─ switchProp.set(true)                     // 先设置开关属性，触发 Property 链
  └─ EditorOrchestrator.setDisplay(true)      // 再更新显示（此时 switchProp 已为 true）
    → notifyPropertyHasChanged(true)
      → for (OnPropertyChangeListener listener : snapshot)
        → EditorOrchestrator.onPropertyChange(true)  // mIsInEditMode = true
        → DebugHooks.LegacyHook.onPropertyChange(true)  // mDebugLayout = true
        → DebugHooks.ModernHook.onPropertyChange(true)   // mDebugLayout = true
        → DebugHooks.DisplayHook.onPropertyChange(true)  // mDebugLayout = true
```

`switchProp` 上有 4 个监听者：

| 监听者 | 作用 |
|--------|------|
| `EditorOrchestrator` | 设置 `mIsInEditMode`，控制编辑面板显示 |
| `DebugHooks.LegacyHook` | 设置 `mDebugLayout`（Android < 10） |
| `DebugHooks.ModernHook` | 设置 `mDebugLayout`（Android >= 10） |
| `DebugHooks.DisplayHook` | 设置 `mDebugLayout`（DisplayProperties） |

## ViewController 规则执行管线

`ViewController` 是规则执行的门面层，负责将 `RuleRecord`（app 模块）转换为 `RuleMatchSpec`（engine 模块），并分派给对应的 Applier 执行。

### 规则转换管线

```
RuleRecord (app模块)
  → RuleMapper.toEngine(rule)           // 编译期安全的字段拷贝
    → RuleMatchSpec (engine DTO, 41个字段)
      → getMatchSpec() → MatchSpec      // 给 IMatcher 使用
      → getActionSpec() → ActionSpec    // 给 RuleApplier 使用
```

`RuleMapper.toEngine()` 将 `RuleFields` 接口的 41 个 getter 逐个拷贝到 `RuleMatchSpec`。编译期安全意味着新增字段时，若 `RuleMapper.copyTo()` 未更新，会导致编译器报错。

`RuleMatchSpec` 内部分离为两个职责规格：

- `MatchSpec`：纯匹配字段（activityClass, viewClass, resourceName, depth, itemPath 等），供 `CompositeMatcher` 匹配用
- `ActionSpec`：纯动作字段（visibility, modWidth, modHeight, modAlpha, modText, modImagePath, orig*），供 `RuleApplier` 应用/撤销用

### 规则匹配策略（同步匹配 + 批量匹配）

```java
// applyRuleBatch 为同步匹配+应用：
//   所有调用路径（onRulesChanged、onGlobalLayout、decorView.post）均已在主线程上

int applyRuleBatch(Activity activity, List<RuleRecord> rules, Runnable onComplete) {
    ViewGroup decorView = getDecorView(activity);
    int appliedCount = 0;

    // === 同步匹配 ===
    List<com.kaisar.xposed.godmode.engine.rule.MatchSpec> batchSpecs = ...;
    if (!batchSpecs.isEmpty()) {
        Map<Integer, List<View>> batchResults =
                getMatcher().matchAllViewsBatch(decorView, batchSpecs);
        // 收集匹配结果
    }

    // 非 repeatable 规则 → 逐条 matchView
    for (RuleRecord rule : rules) {
        View view = getMatcher().matchView(decorView,
                toEngineRule(rule).getMatchSpec());
        if (view != null) pending.add(view);
    }

    // === 同步应用 ===
    for (MatchTask task : pending) {
        if (applyRule(task.view, task.rule)) {
            appliedCount++;
        }
    }
    if (onComplete != null) onComplete.run();  // 释放 mApplying
    return appliedCount;
}
```

### RemoveApplier

使用 `SparseArray<Pair<WeakReference<View>, ViewProperty>>` 缓存已屏蔽的 View 及其原始属性：

- `apply()`：`setAlpha(0f)` + `setClickable(false)` + 根据 `visibility` 设置 LayoutParams（GONE 时宽高归零，INVISIBLE 时保留原始宽高） + `requestLayout()` + `ViewCompat.setVisibility()`
- `revoke()`：从缓存读取 `ViewProperty` 恢复 alpha, clickable, visibility, layoutParams
- `clearCache()`：在 `onRulesChanged` 时调用，清除失效缓存

### ModifyApplier

使用 `WeakHashMap<View, AppliedState>` 记录已应用视图的完整原始状态，并用规则 spec hash 防止异步图片回调落到过期状态：

- `apply()` 执行顺序：applyDimensions → applyAlpha → applyOffset → applyText → applyImage
- 重复应用前先恢复旧状态，再捕获新的 `AppliedState`，避免修改规则叠加污染原始布局
- 图片加载通过 `ImageLoader` 回调从 system_server 获取 `ParcelFileDescriptor`，使用 `SoftReference<Bitmap>` 做二级缓存
- `revoke()` / `onViewRecycled()` 时恢复宽高、边距、alpha、文本与图片；异步图片加载会校验 View 仍 attached 且 spec hash 未变化

全部 Applier 采用 DCL 单例懒加载。

## BlockHandler 粒子动画

`BlockHandler.execute()` 执行视图屏蔽的完整操作，包含三步：

```
用户点击"屏蔽" → performBlock(activity, container)
  → 截取当前界面快照 (BitmapUtils.snapshotView)
  → BlockHandler.execute():
      1. createRule: RuleRecordFactory.makeRemoveRule(view, isInfoFlowMode)
          捕获 viewClass, depth, x, y, width, height, text, resourceName, activityClass
          isInfoFlowMode 由 ModuleBootstrap.getEditorOrchestrator().isInfoFlowMode() 提供
      2. ParticleView: 创建粒子破碎动画视图
         particleView.attachToContainer(container)  // 添加到 DecorView
         particleView.boom(view)                     // 开始粒子动画
      3. onAnimationStart:
         viewRule.visibility = View.GONE
         ViewController.applyRule(view, viewRule)   // 立即隐藏目标视图
      4. onAnimationEnd:
         BitmapUtils.drawRectMask(snapshot, viewRule.x, viewRule.y, viewRule.width, viewRule.height) // 在快照上绘制屏蔽标记
         particleView.detachFromContainer()           // 移除粒子视图
         TaskExecutor.executeIo(() → {
           ruleEditor.writeRule(packageName, viewRule, snapshot) // 默认 RuleEditorClient 通过 IPC 持久化
           recycleNullableBitmap(snapshot)
         })
```

 完整 IPC 写路径：`IRuleEditor.writeRule()` → `RuleEditorClient` → AIDL Binder → `RuleServiceServer.writeRule()` → `RuleRepository` → 保存截图并更新 `RuleCache` + `RuleStore` → `ObserverRegistry` 通知观察者。

## PreviewHandler 预览

`PreviewHandler` 使用简单的状态切换实现"先预览再确认"的屏蔽体验：

| 操作 | 方法 | 行为 |
|------|------|------|
| 预览 | `startPreview(view, maskView, callback)` | 创建移除规则 `visibility=GONE` → `ViewController.applyRule()` 隐藏视图 → 清除 MaskView 高亮 |
| 恢复 | `restorePreview(maskView, selectedView, callback)` | 设置 `visibility=VISIBLE` → `ViewController.revokeRule()` 恢复显示 → 重绘 MaskView 选中框 |

三个内部状态：`mPreviewView`（预览目标）、`mPreviewRule`（临时规则）、`mIsPreviewing`（是否预览中）。预览规则不持久化，仅存在于内存中。

## 整体架构总图

```
┌───────────────────────────────────────────────────────────────────────────┐
│                     GodModePro 生命周期与 Hook 架构总图                      │
└───────────────────────────────────────────────────────────────────────────┘

  Zygote 阶段:
  ┌───────────────────────────────────────┐
  │  ModuleBootstrap.initZygote()         │
  │  → ModuleResources.init()             │
  │    → 反射创建 AssetManager + Resources │
  └───────────────────────────────────────┘

  handleLoadPackage 分流:
  ┌──────────────────────────────────────────────────────┐
  │  "android" & !isFirstApplication                     │
  │  → 输出跳过日志（区分"未激活"与"初始化被跳过"）             │
  ├──────────────────────────────────────────────────────┤
  │  "android" & isFirstApplication (system_server)      │
  │  → ServiceBootstrapper.bootstrap()                   │
  │    ├─ XServiceManager.setLogDelegate()               │
  │    ├─ XServiceManager.initForSystemServer()          │
  │    │  └─ installClipboardTransactionHook()           │
│   ├─ XServiceManager.registerService("godmode", ...)│
  │    └─ XServiceManager.flushRegisteredServices()      │
  │      → RuleServiceServer                             │
  │        ├─ RuleRepository (RuleCache + RuleStore)         │
  │        ├─ ObserverRegistry                           │
  │        ├─ PermissionEnforcer                         │
  │        └─ GodModeProLog                             │
  └──────────────────────────────────────────────────────┘
                     │
  ┌───────────────────────────────────────────┐
  │  普通应用                                  │
  │  → AppInjector.inject()                   │
  │    ├─ LogBridge/ServiceConnection 握手     │
  │    ├─ HookRegistry.registerAll()（物理 Hook）│
  │    ├─ 装配 gate/Port/Coordinator/选图口    │
  │    ├─ EventBus 注册订阅者                  │
  │    │   → ModuleResources.injectInto()     │
  │    │   → EditorOrchestrator.setDisplay    │
  │    └─ ObserverCenter.addObserver()         │
  └───────────────────────────────────────────┘

  注册的 Hook:
  ┌───────────────────────────────────────────────┐
  │  1. ActivityCreateHook (onCreate)             │
  │     → 注入模块资源 + 发布 CREATE               │
  │  2. LifecycleHooks (onPostResume/onDestroy)   │
  │     → 发布 ActivityLifecycleEvent 到 EventBus │
  │     → RESUME 唯一源为 onPostResume             │
  │  3. ActivityResultHook (onActivityResult)     │
  │     → 图片选择端口实现，交付属性面板            │
  │                                               │
  │  4. DebugHooks                                │
  │     ├─ SystemProperties (Legacy/Modern)       │
  │     ├─ DisplayProperties.debug_layout()       │
  │     └─ onDebugDrawMargins 抑制                │
  │                                               │
  │  5. TouchHook (View.dispatchTouchEvent)       │
  │     → EditorOrchestrator.onTouchEvent()       │
  │                                               │
  │  6. KeyHook (dispatchKeyEvent)                │
  │     → 音量键 → 面板切换/导航                     │
  └───────────────────────────────────────────────┘

 规则变更流程:
 ┌────────────────┐    ┌──────────────────┐   ┌──────────────┐
 │  system_server │    │  ServiceObserver │   │  EventBus    │
 │  推送新规则      │──→ │  (IPC Binder)    │──→│  post事件    │
 │  (观察者)       │    │  Handler切换线程  │   │  RulesChanged│
 └────────────────┘    └──────────────────┘   └───────┬──────┘
                                                      │
                           ┌──────────────────────────┘
                           │
                           ▼
  ┌───────────────────────────────────────────────────────┐
  │  RuleLifecycleManager.onRulesChanged()                │
  │  ├─ 显式 old/new 快照 + RuleDiff.compute()            │
  │  ├─ 撤销旧规则 (按 isModifyRule 分离，先于缓存失效)     │
  │  ├─ 应用新规则（只读快照）→ ViewController.applyRuleBatch() │
  │  └─ scheduleRuleReapplication (主线程合并排程)          │
 └───────────────────────────────────────────────────────┘
                           │
                           ▼
 ┌───────────────────────────────────────────────────────┐
 │  ViewController.applyRuleBatch()                      │
 │  → RuleMapper.toEngine (RuleFields→RuleMatchSpec)     │
 │    → getMatchSpec() → CompositeMatcher.matchView()    │
 │    → getActionSpec() → RuleApplier.apply()            │
 │      ├─ RemoveApplier: α=0, clickable=false, GONE     │
 │      │   + SparseArray 缓存原始属性                     │
 │      └─ ModifyApplier: dims/alpha/offset/text/image   │
 │          + WeakHashMap< View, AppliedState >           │
 └───────────────────────────────────────────────────────┘

  Property 响应式链:
  ┌──────────────┐
  │ switchProp   │  ← ModuleBootstrap.switchProp (static)
  │ (AtomicRef)  │
  └──────┬───────┘
        │ set(true/false)
        │
        ├──→ EditorOrchestrator.onPropertyChange (编辑模式开关)
        │     → mIsInEditMode = enable
        │
        ├──→ DebugHooks.LegacyHook.onPropertyChange
        │     → mDebugLayout = enable
        │
        ├──→ DebugHooks.ModernHook.onPropertyChange
        │     → mDebugLayout = enable
        │
        └──→ DebugHooks.DisplayHook.onPropertyChange
              → mDebugLayout = enable
```

## 核心类一览

| 类 | 包路径 | 职责 |
|----|--------|------|
| `ModuleBootstrap` | `inject/` | Xposed 主入口，包分流、注入编排 |
| `ServiceBootstrapper` | `inject/` | system_server 服务引导（原 `bootstrapSystemService()`） |
| `AppInjector` | `inject/` | 目标应用注入编排（原 `injectIntoTargetApp()`），握手经 `ServiceConnection`，日志经 `LogBridge`，观察者经 `ObserverCenter` 真单例 |
| `HookRegistry` | `inject/` | 物理 Hook 统一注册（原 `registerHooks()`）；不再注册 EventBus，`coreReady` 仅为 `onCreate/onPostResume/onDestroy` 三项物理口径 |
| `LifecycleHooks` | `inject/hooks/` | Activity 生命周期 Hook（onCreate→CREATE，onPostResume→RESUME 唯一源，onDestroy→DESTROY，发布 EventBus 事件） |
| `RuleLifecycleManager` | `orchestrator/` | 规则生命周期管理器（@Subscribe 消费 app 层事件，应用/撤销规则；实现 `RecyclerBindingPort` 运行时侧） |
| `RecyclerBindingPort` | `orchestrator/` | 绑定端口契约；运行时与静态钩子解耦，RLM 实现运行时侧，`RecyclerBindingSource` 转发装配侧 |
| `RecyclerBindingCoordinator` | `orchestrator/` | 绑定协调器；持有 token/epoch 与 repeatable 匹配应用逻辑，RAH 只做拦截转译 |
| `ActivityResultHook` | `inject/hooks/` | 图片选择端口 inject 侧实现（`onActivityResult`），装配给属性面板持有 |
| `DebugHooks` | `inject/hooks/` | 调试布局模式 |
| `InteractionHooks` | `inject/hooks/` | 触摸事件 Hook + 音量键 Hook |
| `TouchHook` | `inject/hooks/` | 触摸事件拦截 |
| `KeyHook` (InteractionHooks 内部类) | `inject/hooks/InteractionHooks.java` | 音量键控制 |
| `ModuleResources` | `inject/` | 模块资源管理（跨进程资源注入） |
| `ViewController` | `orchestrator/` | 视图分发器，将规则分发到 engine 执行器 |
| `EditorOrchestrator` | `editor/` | 编辑面板协调器 |
| `BlockHandler` | `editor/` | 粒子动画 + 屏蔽流程编排 |
| `PreviewHandler` | `editor/` | 预览模式状态管理 |
| `ServiceObserver` | `ipc/` | IPC 观察者，主线程桥接 |
| `GodModeApplication` | — | Application 子类，安装崩溃捕获 |

## 关键设计决策总结

| 决策 | 实现 | 理由 |
|------|------|------|
| Activity 引用持有 | `WeakHashMap<Activity, Listener>` + `WeakReference<Activity>` 双重弱引用 | Activity 销毁时自动回收，避免内存泄漏 |
| 属性响应 | `AtomicReference` 引用比较 + 同步 Listener 快照 | 线程安全 set，避免 ConcurrentModificationException |
| 规则差异计算 | `RuleDiff.compute()` + 分离撤销（revRemove/revModify） | 增量更新，只撤销实际变化的部分 |
| 布局重应用排程 | 主线程 `post` + Activity 级合并 | 应对 RecyclerView 动态内容，合并重复请求并尽快重应用 |
| RecyclerView Hook | 全局单次惰性安装 | 运行时确认类存在，避免类加载失败 |
| 模块资源注入 | `AssetManager.addAssetPath()` 反射 | 使目标应用能加载 GodModePro 的 UI 资源 |
