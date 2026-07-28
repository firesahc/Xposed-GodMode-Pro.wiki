# Xposed 钩子清单

> **版本与权威性：** 本页是正式版 **v6.8.0** 的 Hook 清单，不是开发中版本的架构清单。规范性设计以主仓库 [`docs/`](https://github.com/firesahc/Xposed-GodMode-Pro/tree/main/docs) 为准。

模块通过 Xposed 框架在目标应用进程注入以下钩子。入口点为 `inject` 包下的 `ModuleBootstrap`，负责协调 Zygote 初始化、系统服务注入及目标应用注入。完整的注入流程和实现细节请参见 [Xposed注入详解](Xposed注入详解)。

## 注入点总览

| 目标类 | 方法 | 用途 |
|--------|------|------|
| `Activity` | `onCreate(Bundle)` | 注入模块资源、显示编辑面板 |
| `Activity` | `onResume()` | 记录当前 Activity 引用 |
| `Activity` | `onPostResume()` | `LifecycleHooks` 发布 Activity RESUME 事件，`RuleLifecycleManager` 消费后注册布局监听并应用规则 |
| `Activity` | `onDestroy()` | `LifecycleHooks` 发布 Activity DESTROY 事件，`RuleLifecycleManager` 消费后清理监听器和 Activity 级缓存 |
| `Activity` | `dispatchKeyEvent(KeyEvent)` | 音量键控制编辑面板 |
| `View` | `dispatchTouchEvent(MotionEvent)` | 触摸交互（点击选择，编辑操作由工具栏处理） |
| `RecyclerView.Adapter` | `notifyDataSetChanged()` | 数据变更后重新应用规则 |
| `RecyclerView.Adapter` | `onViewRecycled(ViewHolder)` | View 回收时撤销所有已应用规则，防止缓存误命中（根因修复：消除信息流规则逐步吞噬元素） |
| `RecyclerView.Adapter` | `bindViewHolder(ViewHolder, int)` | item 绑定完成后快速应用可重复规则，减少动态列表闪烁 |
| `IClipboard.Stub` | `onTransact(int, Parcel, Parcel, int)` | system_server 中处理 XServiceManager 私有事务码 |

## 注入流程

```
initZygote()
  └─ ModuleResources.init() — 准备模块资源 (AssetManager)

ModuleBootstrap.handleLoadPackage(lpparam)  [inject]
  ├─ "android" & !isFirstApplication
  │    └─ 输出跳过日志（区分"未激活"与"初始化被跳过"）
  │
  ├─ "android" & isFirstApplication (system_server)
  │    └─ ServiceBootstrapper.bootstrap()
  │        ├─ XServiceManager.setLogDelegate()
  │        ├─ XServiceManager.initForSystemServer()
  │        │   └─ installClipboardTransactionHook()
  │        ├─ XServiceManager.registerService("godmode", RuleServiceServer)
  │        └─ XServiceManager.flushRegisteredServices()
  │
  └─ 普通应用 → AppInjector.inject()
       ├─ hookActivityOnResume() — 记录当前 Activity
       ├─ hookActivityOnCreate() — 注入资源 + 显示面板
       ├─ HookRegistry.registerAll()  [inject/hooks]
       │    ├─ LifecycleHooks (发布 Activity 生命周期事件)
       │    ├─ DebugHooks (调试布局边界)
       │    ├─ TouchHook (触摸事件拦截)
       │    └─ KeyHook (音量键事件)
       ├─ EventBus.register(RuleLifecycleManager)
       └─ registerObserver() — 注册 IPC 观察者
```

## Hook 概览

| Hook | 拦截点 | 功能 |
|------|--------|------|
| **ActivityResumeHook** | `Activity.onResume` | 记录当前 Activity |
| **ActivityCreateHook** | `Activity.onCreate` | 注入模块资源 + 编辑面板 |
| **LifecycleHooks** | `onPostResume` / `onDestroy` | Activity 生命周期事件发布到 EventBus；规则应用由 `RuleLifecycleManager` 消费事件完成 |
| **DebugHooks** | `SystemProperties.get` / `DisplayProperties.debug_layout` | 调试布局模式，显示视图边界 |
| **TouchHook** | `View.dispatchTouchEvent` | 触摸事件拦截，转发到编辑器交互系统 |
| **KeyHook** | `Activity.dispatchKeyEvent` | 音量键控制编辑面板和节点导航 |

> 每个 Hook 的详细实现和设计决策见 [Xposed注入详解](Xposed注入详解)。
