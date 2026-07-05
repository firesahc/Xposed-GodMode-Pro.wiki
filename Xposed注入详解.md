## 概述

Xposed-GodModePro 的注入层是连接 Xposed Framework 和 GodModePro 业务逻辑的桥梁。它负责在 Zygote 进程初始化和应用加载阶段完成资源准备、Hook 注册、规则分发和编辑模式管理。入口类 `ModuleBootstrap`（位于 `com.kaisar.xposed.godmode.inject` 包）同时实现了 `IXposedHookZygoteInit` 和 `IXposedHookLoadPackage` 两个接口。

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
          ├─ hookActivityOnResume()
          ├─ hookActivityOnCreate()
          ├─ HookRegistry.registerAll()            // 原 registerHooks()
          └─ registerObserver()
```

### "android" 包 → ServiceBootstrapper.bootstrap()

当加载的包名为 `"android"` 时，说明当前进程是 `system_server`。首先检查 `isFirstApplication` 标志：如果为 `false`（LSPosed 可能跳过初始化），输出明确警告日志区分"未激活"与"初始化被跳过"两种场景。仅当 `isFirstApplication == true` 时才执行注入：

1. **设置日志委托**：`XServiceManager.setLogDelegate()` 将 XServiceManager 的日志桥接到 `Logger` 系统，同时写入 logcat 和 `godmodepro.log`
2. **安装 clipboard 私有事务桥**：`XServiceManager.initForSystemServer()` 在 `system_server` 中 Hook `IClipboard.Stub.onTransact()`，仅处理 XServiceManager 私有事务码（`TRANSACTION_ping` / `TRANSACTION_getService` / `TRANSACTION_getStatus`），普通剪贴板事务继续交给系统原始实现。**自 `e8e72a6` 起返回 `boolean`**，若桥接安装失败（如 `system_server` 中找不到目标类或 Hook 失败），通过 `Logger.e` 输出 `XServiceManager.getLastError()` 到日志，便于排查模块未生效原因
3. **注册延迟服务**：`XServiceManager.registerService("godmode", RuleServiceServer::new)` 向 XServiceManager 注册 GodMode 服务工厂，存入 `SERVICE_FETCHERS` 延迟注册表
4. **主动触发创建**：`XServiceManager.flushRegisteredServices()` 立即获取系统 `Context` 并调用 `initializeRegisteredServices()` 创建所有延迟服务。解决旧方案中 clipboard 已注册导致延迟服务永不创建的竞态问题
5. `RuleServiceServer` 在 SystemServer 进程中运行，负责规则持久化、观察者管理和编辑模式状态管理

### 普通应用 → AppInjector.inject()

对于非系统应用，执行完整的四步注入流程。

注入前会先检查进程名，只有 `processName == packageName` 的主进程才安装编辑 Hook；非主进程会记录跳过日志并返回。这样可以降低浏览器、WebView 和多进程应用中的全局副作用。阻断列表命中时同样会在安装 Hook 前跳过。

## AppInjector.inject() 四步注入

```java
// AppInjector.inject() 内部实现，由 ModuleBootstrap.handleLoadPackage() 调用
void inject(XC_LoadPackage.LoadPackageParam lpp, String packageName) {
    hookActivityOnResume();         // 1. 记录当前 Activity
    hookActivityOnCreate();         // 2. 注入模块资源 + 编辑器面板
    HookRegistry.registerAll();     // 3. 注册四大 Hook
    registerObserver(packageName);  // 4. IPC 观察者注册
}
```

| 步骤 | 方法 | 作用 |
|------|------|------|
| 1 | `hookActivityOnResume()` | Hook `Activity.onResume()`，在 `afterHookedMethod` 中调用 `sEditorOrchestrator.setActivity()`，用 `WeakReference<Activity>` 记录当前前台 Activity |
| 2 | `hookActivityOnCreate()` | Hook `Activity.onCreate(Bundle)`，调用 `ModuleResources.injectInto()` 注入模块资源；若编辑模式开关开启（`switchProp.get() == true`），通过 `DecorView.post()` 异步调用 `sEditorOrchestrator.setDisplay(true)` 显示编辑面板 |
| 3 | `HookRegistry.registerAll()` | (原 `registerHooks()`) 注册四个核心 Hook：LifecycleObserver、DebugLayoutHook、TouchHook、ActivityKeyHook |
| 4 | `registerObserver()` | 通过 `RuleServiceClient.getDefault().addObserver(packageName, new ServiceObserver())` 注册 IPC 观察者，接收 system_server 推送的编辑模式和规则变更通知 |

## 四大 Hook 详解

### 1. LifecycleObserver — 生命周期观察者

LifecycleObserver 是整个规则应用的生命周期中枢，227 行代码，管理 Activity 的注册、规则应用、防抖调度和 RecyclerView 动态内容处理。

**双重角色：**

- **XC_MethodHook** — 拦截 `Activity.onPostResume` 和 `Activity.onDestroy`
- **EventBus @Subscribe** — 接收 `RulesChangedEvent` 规则变更事件

```java
LifecycleObserver lifecycleObserver = new LifecycleObserver();
sEventBus.register(lifecycleObserver);   // EventBus 订阅者注册
XposedHelpers.findAndHookMethod(Activity.class, "onPostResume", lifecycleObserver);
XposedHelpers.findAndHookMethod(Activity.class, "onDestroy", lifecycleObserver);
```

#### WeakHashMap<Activity, OnLayoutChangeListener>

```java
private final WeakHashMap<Activity, OnLayoutChangeListener> mActivities = new WeakHashMap<>();
```

使用 `WeakHashMap` 持有关键 Activity 引用，确保 Activity 销毁后自动从集合中移除，不会阻止 GC 回收。

#### OnGlobalLayoutListener 注册与注销

- **onPostResume**：Activity 首次 `onPostResume` 时（`!mActivities.containsKey(activity)`），调用 `getDecorView(activity)` 安全获取 DecorView（含 null 防护和异常捕获），创建 `OnLayoutChangeListener`，通过 `decorView.getViewTreeObserver().addOnGlobalLayoutListener(listener)` 注册布局变化监听，将 `activity→listener` 存入 `mActivities`。最后立即调用 `decorView.post(listener::applyRuleIfMatchCondition)` 在下一帧首次应用规则。
- **onDestroy**：从 `mActivities` 中移除 listener，调用 `removeLayoutListener(activity, listener)` 注销监听（内部检查 `ViewTreeObserver.isAlive()` 防止在已销毁视图树上操作），清理防抖排程。**自 `96ca5028` 起**，额外清除 `ViewController` 中 `CompositeMatcher` 的 RecyclerView 收集缓存（`invalidateRecyclerCache()`），释放对已销毁 DecorView 的弱引用。

#### 辅助方法（v2.0 新增）

```java
private static ViewGroup getDecorView(Activity activity) {
    // null 安全 + 异常捕获，替代原始的裸露 getDecorView() 调用
    if (activity == null || activity.getWindow() == null) return null;
    try {
        return (ViewGroup) activity.getWindow().getDecorView();
    } catch (Exception e) {
        return null;
    }
}

private static void removeLayoutListener(Activity activity,
        OnLayoutChangeListener listener) {
    if (listener == null) return;
    ViewGroup decorView = getDecorView(activity);
    if (decorView == null) return;
    ViewTreeObserver observer = decorView.getViewTreeObserver();
    if (observer != null && observer.isAlive()) {
        observer.removeOnGlobalLayoutListener(listener);
    }
}
```

`removeLayoutListener` 的 `isAlive()` 检查防止了 `onDestroy` 时视图树已销毁但仍尝试移除监听器的潜在崩溃。

#### 双层守卫机制（mApplying + mSelfTriggeredLayout）

`OnLayoutChangeListener` 内部使用两个 `volatile boolean` 标志防止反馈循环：

```java
private volatile boolean mApplying;              // 同步守卫：同一调用链内防止重入
volatile boolean mSelfTriggeredLayout;          // 异步守卫：跳过规则应用自身触发的 onGlobalLayout

void applyRuleIfMatchCondition() {
    if (mApplying) return;
    mApplying = true;
    mSelfTriggeredLayout = true;   // 标记：本次 applyRuleBatch 会触发 requestLayout
    try {
        ViewController.getDefault().applyRuleBatch(activity, rules,
                () -> mApplying = false);
    } catch (Exception e) {
        mApplying = false;
        mSelfTriggeredLayout = false;
    }
}
```

**自 `3cfeea17` 起**，`applyRuleIfMatchCondition` 在进入匹配阶段前调用 `CompositeMatcher.invalidateRecyclerCache()` 清除过时的 RecyclerView 收集缓存。这确保 Fragment 切换后新增的 RecyclerView（或被过时缓存遗漏的节点）能在本轮匹配中被重新扫描到。

**反馈循环问题**：`applyRuleBatch` 内部修改 View 属性（`setVisibility(GONE)`、`setAlpha(0)`）会触发 `requestLayout()`，下一次 layout pass 的 `onGlobalLayout` 回调又会进入 `applyRuleIfMatchCondition`，形成跨帧反馈循环。

**双层守卫设计**：

| 守卫 | 作用域 | 拦截对象 | 复位时机 |
|------|--------|---------|---------|
| `mApplying`（同步） | 同一调用链 | 递归/重入的 `applyRuleIfMatchCondition` | `onComplete` 回调立即复位 |
| `mSelfTriggeredLayout`（异步） | 跨帧 | `requestLayout` 延迟触发的下一轮 `onGlobalLayout` | 被拦截的那次 `onGlobalLayout` 回调中复位 |

**触发路径**：
- `applyRepeatableRulesToBoundItem`（`bindViewHolder` 快速路径）中的 `ViewController.applyRule()` — 会触发 `requestLayout`
- `applyRuleIfMatchCondition` 中的 `applyRuleBatch` — 批量修改视图触发 `requestLayout`
- 两条路径都会先设置 `mSelfTriggeredLayout = true`，下一次 `onGlobalLayout` 检测到标志后跳过，精确阻断反馈循环

#### WeakReference<Activity>

`OnLayoutChangeListener` 内部类中用 `WeakReference<Activity>` 持有 Activity 引用，配合 `Preconditions.checkNotNull(activityReference.get())` 做安全访问，防止在 listener 回调时 Activity 已被销毁。

#### 主线程合并排程（scheduleRuleReapplication）

```java
private void scheduleRuleReapplication(final Activity activity) {
    synchronized (mPendingReapply) {
        Runnable existing = mPendingReapply.get(activity);
        if (existing != null) mDebounceHandler.removeCallbacks(existing);
        Runnable r = () -> {
            synchronized (mPendingReapply) { mPendingReapply.remove(activity); }
            OnLayoutChangeListener listener = mActivities.get(activity);
            if (listener != null) listener.applyRuleIfMatchCondition();
        };
        mPendingReapply.put(activity, r);
        mDebounceHandler.post(r);
    }
}
```

合并排程机制使用 `WeakHashMap<Activity, Runnable>` 作为队列，每个 Activity 独立排程：

- 旧任务删除：如果该 Activity 已有待执行任务，先 `removeCallbacks` 撤销
- 新任务加入：创建新 Runnable，投递到主线程消息队列尾部执行
- 触发路径：
  - `onPostResume` 首次注册时调用一次
  - `onRulesChanged` 规则变更时对所有存活 Activity 调度重应用
  - `installRecyclerViewHooks` 中 RecyclerView 的 `notifyDataSetChanged` 被 Hook，仅对有匹配规则的 Activity 调度重应用

这种方式移除了固定 200ms 等待窗口，但仍能在同一主线程队列内合并重复请求，尽快重新应用规则，减少动态元素先显示再被隐藏或修改的闪烁时间。

#### 规则差异计算（onRulesChanged）

```
onRulesChanged(RulesChangedEvent event):
  1. 空值检查，新规则为 null 直接返回
  2. equals() 去重 — 如果新旧规则完全一致则跳过
  3. 计算 diff：
     for each (activityClass → List<RuleRecord>) :
       oldRules = mActRules.get(key)
       oldRules.removeAll(newRules)    // 移除重叠部分
     → oldRules 中剩余的是"在旧中但不在新中"的 → 需要撤销
  4. 撤销旧规则：
     遍历 mActRules 中剩余条目，按 isModifyRule() 分离为 revRemove 和 revModify
     对 mActivities 中匹配的 Activity 分别调用 revokeRuleBatch
  5. 清理并应用新规则：
     mActRules.clear()
     mActRules.putAll(newActRules)      // 更新缓存
     对所有匹配 Activity 调用 applyRuleBatch
   6. 仅对有匹配规则的 Activity 调用 scheduleRuleReapplication（主线程合并排程）
```

撤销阶段分离移除规则和修改规则的原因：`revokeRuleBatch` 内部调用 `RemoveApplier.revoke()` 或 `ModifyApplier.revoke()`，两者的恢复逻辑不同。

#### RecyclerView Hook 惰性安装

```java
private void installRecyclerViewHooks(Activity activity) {
    if (mRecyclerViewHooksInstalled) return;  // 全局只装一次
    try {
        Class<?> adapterClass = XposedHelpers.findClass(
            "androidx.recyclerview.widget.RecyclerView$Adapter", activity.getClassLoader());
        XposedHelpers.findAndHookMethod(adapterClass, "notifyDataSetChanged", new XC_MethodHook() {
            @Override
            protected void afterHookedMethod(MethodHookParam param) {
                if (mActRules.isEmpty()) return;
                for (Map.Entry<String, List<RuleRecord>> entry : mActRules.entrySet()) {
                    for (Activity act : mActivities.keySet()) {
                        if (act != null && !act.isFinishing()
                                && TextUtils.equals(act.getComponentName().getClassName(), entry.getKey()))
                            scheduleRuleReapplication(act);
                    }
                }
            }
        });
        XposedHelpers.findAndHookMethod(adapterClass, "bindViewHolder",
                viewHolderClass, int.class, new XC_MethodHook() {
                    @Override
                    protected void afterHookedMethod(MethodHookParam param) {
                        View itemView = (View) XposedHelpers.getObjectField(param.args[0], "itemView");
                        applyRepeatableRulesToBoundItem(itemView);
                    }
                });
        mRecyclerViewHooksInstalled = true;
    } catch (Throwable t) {
        // RecyclerView not in classpath — 静默跳过
    }
}
```

关键设计点：

- **惰性安装**：在第一个 Activity 的 `onPostResume` 时才会尝试安装，而非在 `handleLoadPackage` 时
- **全局一次性**：`mRecyclerViewHooksInstalled` 标志位确保全局只安装一次 Hook
- **动态内容保护**：当 `notifyDataSetChanged` 被调用时，仅对有匹配规则的 Activity 重新调度规则
- **绑定快速路径**：当 `bindViewHolder` 完成后，直接对当前 itemRoot 应用 repeatable 规则，减少等待全局布局回调和整树重扫的闪烁窗口。应用规则后设置 `mSelfTriggeredLayout` 标志，防止本次修改触发的 `onGlobalLayout` 回调引发不必要的全树扫描。
- **静默降级**：如果目标应用未使用 RecyclerView，`findClass` 抛出异常被捕获，不阻止其他功能

### 2. DebugLayoutHook — 调试布局模式

采用策略模式处理不同 Android 版本的差异：

```
DebugLayoutHook.install(switchProp)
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

三个 Hook 内部类（`LegacyHook`、`ModernHook`、`DisplayHook`）继承自 `BaseDebugHook`，该类同时实现了 `Property.OnPropertyChangeListener<Boolean>`，当 `switchProp` 变化时设置 `volatile boolean mDebugLayout` 标志。Hook 回调的 `beforeHookedMethod` 中检查该标志决定是否拦截。

### 3. TouchHook — 触摸事件拦截

Hook `View.dispatchTouchEvent(MotionEvent)`，将全局触摸事件转发给 `EditorOrchestrator.onTouchEvent()`。在编辑模式下，`TouchHook.beforeHookedMethod()` 中如果触控被处理（返回 `true`），则调用 `param.setResult(true)` 消费事件，阻止事件继续传递给目标应用。

```java
TouchHook touchHook = new TouchHook(sEditorOrchestrator);
switchProp.addOnPropertyChangeListener(sEditorOrchestrator);
XposedHelpers.findAndHookMethod(View.class, "dispatchTouchEvent", MotionEvent.class, touchHook);
```

### 4. ActivityKeyHook — 音量键控制

Hook `Activity.dispatchKeyEvent(KeyEvent)`，在编辑模式下拦截音量键：

- 音量上/下键（`ACTION_UP` 事件）切换编辑面板的显示状态
- 在键盘选择模式下（`isKeySelecting()`），音量键的 `ACTION_DOWN` 事件驱动节点导航

```java
ActivityKeyHook keyHook = new ActivityKeyHook(sEditorOrchestrator);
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
        → DebugLayoutHook.LegacyHook.onPropertyChange(true)  // mDebugLayout = true
        → DebugLayoutHook.ModernHook.onPropertyChange(true)   // mDebugLayout = true
        → DebugLayoutHook.DisplayHook.onPropertyChange(true)  // mDebugLayout = true
```

`switchProp` 上有 4 个监听者：

| 监听者 | 作用 |
|--------|------|
| `EditorOrchestrator` | 设置 `mIsInEditMode`，控制编辑面板显示 |
| `DebugLayoutHook.LegacyHook` | 设置 `mDebugLayout`（Android < 10） |
| `DebugLayoutHook.ModernHook` | 设置 `mDebugLayout`（Android >= 10） |
| `DebugLayoutHook.DisplayHook` | 设置 `mDebugLayout`（DisplayProperties） |

## ViewController 规则执行管线

`ViewController` 是规则执行的门面层，负责将 `RuleRecord`（app 模块）转换为 `RuleMatchSpec`（engine 模块），并分派给对应的 Applier 执行。

### 规则转换管线

```
RuleRecord (app模块)
  → RuleMapper.toEngine(rule)           // 编译期安全的字段拷贝
    → RuleMatchSpec (engine DTO, 39个字段)
      → getMatchSpec() → MatchSpec      // 给 IMatcher 使用
      → getActionSpec() → ActionSpec    // 给 RuleApplier 使用
```

`RuleMapper.toEngine()` 将 `RuleFields` 接口的 40 个 getter 逐个拷贝到 `RuleMatchSpec`。编译期安全意味着新增字段时，若 `RuleMapper.copyTo()` 未更新，会导致编译器报错。

`RuleMatchSpec` 内部分离为两个职责规格：

- `MatchSpec`：纯匹配字段（activityClass, viewClass, resourceName, depth, itemPath 等），供 `CompositeMatcher` 匹配用
- `ActionSpec`：纯动作字段（visibility, modWidth, modHeight, modAlpha, modText, modImagePath, orig*），供 `RuleApplier` 应用/撤销用

### 规则匹配策略（同步匹配 + 批量匹配）

```java
// applyRuleBatch 为同步匹配+应用：
//   所有调用路径（onRulesChanged、onGlobalLayout、decorView.post）均已在主线程上

void applyRuleBatch(ViewGroup decorView, List<RuleRecord> rules, Runnable onComplete) {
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
        applyRule(task.view, task.rule);
    }
    if (onComplete != null) onComplete.run();  // 释放 mApplying
}
```

### RemoveApplier

使用 `SparseArray<Pair<WeakReference<View>, ViewProperty>>` 缓存已屏蔽的 View 及其原始属性：

- `apply()`：`setAlpha(0f)` + `setClickable(false)` + 根据 `visibility` 设置 LayoutParams（GONE 时宽高归零，INVISIBLE 时保留原始宽高） + `requestLayout()` + `ViewCompat.setVisibility()`
- `revoke()`：从缓存读取 `ViewProperty` 恢复 alpha, clickable, visibility, layoutParams
- `clearCache()`：在 `onRulesChanged` 时调用，清除失效缓存

### ModifyApplier

使用 `WeakHashMap<View, Integer>` 防重复应用：

- `apply()` 执行顺序：applyDimensions → applyAlpha → applyOffset → applyText → applyImage
- 图片加载通过 `ImageLoader` 回调从 system_server 获取 `ParcelFileDescriptor`，使用 `SoftReference<Bitmap>` 做二级缓存
- `revoke()` 时恢复 origWidth/origHeight/origAlpha/origText/origLeftMargin/origTopMargin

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
           RuleServiceClient.writeRule(packageName, viewRule, snapshot) // IPC 持久化
           recycleNullableBitmap(snapshot)
         })
```

完整 IPC 写路径：`RuleServiceClient.writeRule()` → AIDL Binder → `RuleServiceServer.writeRule()` → `WorkflowOrchestrator.writeRule()` → `RuleCacheManager.updateCache()` + `RulePersistManager.safePersistRules()` + `ObserverRegistry.notifyViewRuleChanged()`。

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
  │    ├─ XServiceManager.registerService("godmode", ...)│
  │    └─ XServiceManager.flushRegisteredServices()      │
  │      → RuleServiceServer                             │
  │        ├─ RuleCacheManager                           │
  │        ├─ RulePersistManager                         │
  │        ├─ ObserverRegistry                           │
  │        └─ WorkflowOrchestrator                       │
  └──────────────────────────────────────────────────────┘
                     │
  ┌───────────────────────────────────────────┐
  │  普通应用                                  │
  │  → AppInjector.inject()                   │
  │    ├─ hookActivityOnResume()              │
  │    ├─ hookActivityOnCreate()              │
  │    │   → ModuleResources.injectInto()     │
  │    │   → EditorOrchestrator.setDisplay    │
  │    ├─ HookRegistry.registerAll()          │
  │    └─ registerObserver()                  │
  └───────────────────────────────────────────┘

 注册的 Hook:
 ┌───────────────────────────────────────────────┐
 │  1. LifecycleObserver (onPostResume/onDestroy)│
 │     ├─ XC_MethodHook (拦截生命周期)             │
 │     └─ @Subscribe (EventBus 接收规则变更)       │
 │                                               │
 │  2. DebugLayoutHook                           │
 │     ├─ SystemProperties (Legacy/Modern)       │
 │     ├─ DisplayProperties.debug_layout()       │
 │     └─ onDebugDrawMargins 抑制                │
 │                                               │
 │  3. TouchHook (View.dispatchTouchEvent)       │
 │     → EditorOrchestrator.onTouchEvent()       │
 │                                               │
 │  4. ActivityKeyHook (dispatchKeyEvent)        │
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
 │  LifecycleObserver.onRulesChanged()                   │
 │  ├─ equals 去重                                        │
 │  ├─ 计算 diff (旧规则 removeAll 新规则)                  │
 │  ├─ 撤销旧规则 (按 isModifyRule 分离)                    │
 │  ├─ 应用新规则 → ViewController.applyRuleBatch()        │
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
 │          + WeakHashMap 防重复                          │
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
        ├──→ DebugLayoutHook.LegacyHook.onPropertyChange
        │     → mDebugLayout = enable
        │
        ├──→ DebugLayoutHook.ModernHook.onPropertyChange
        │     → mDebugLayout = enable
        │
        └──→ DebugLayoutHook.DisplayHook.onPropertyChange
              → mDebugLayout = enable
```

## 核心类一览

| 类 | 包路径 | 职责 |
|----|--------|------|
| `ModuleBootstrap` | `inject/` | Xposed 主入口，包分流、注入编排 |
| `ServiceBootstrapper` | `inject/` | system_server 服务引导（原 `bootstrapSystemService()`） |
| `AppInjector` | `inject/` | 目标应用注入编排（原 `injectIntoTargetApp()`） |
| `HookRegistry` | `inject/` | 四大 Hook 统一注册（原 `registerHooks()`） |
| `LifecycleObserver` | `inject/hooks/` | Activity 生命周期监听 + 规则应用/撤销 |
| `DebugLayoutHook` | `inject/hooks/` | 调试布局模式 |
| `TouchHook` | `inject/hooks/` | 触摸事件拦截 |
| `ActivityKeyHook` | `inject/hooks/` | 音量键控制 |
| `ModuleResources` | `inject/` | 模块资源管理（跨进程资源注入） |
| `ViewController` | `runtime/` | 视图分发器，将规则分发到 engine 执行器 |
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
| 规则差异计算 | `removeAll` + 分离撤销（revRemove/revModify） | 增量更新，只撤销实际变化的部分 |
| 布局重应用排程 | 主线程 `post` + Activity 级合并 | 应对 RecyclerView 动态内容，合并重复请求并尽快重应用 |
| RecyclerView Hook | 全局单次惰性安装 | 运行时确认类存在，避免类加载失败 |
| 模块资源注入 | `AssetManager.addAssetPath()` 反射 | 使目标应用能加载 GodModePro 的 UI 资源 |
