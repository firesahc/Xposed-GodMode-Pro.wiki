# Xposed 钩子清单

> **版本与权威性：** 本页反映当前主线 **v6.11.0** 的 Hook 清单。规范性设计以主仓库 [`docs/`](https://github.com/firesahc/Xposed-GodMode-Pro/tree/main/docs) 为准。旧版 v6.8.0 冻结细节见 `docs/6.9-stabilization.md`。

模块通过 Xposed 框架在目标应用进程注入以下钩子。入口点为 `inject/ModuleBootstrap`，`AppInjector` 在 **握手失败或核心 Hook 未就绪时不安装业务 Hook**（避免半初始化进入宿主进程）。完整的注入流程和实现细节请参见 [Xposed注入详解](Xposed注入详解)。

## 注入点总览

| 目标类 | 方法 | 用途 |
|--------|------|------|
| `Activity` | `onCreate(Bundle)` | `ActivityCreateHook` 注入模块资源并发布 CREATE 事件，显示逻辑在 `EditorOrchestrator` 订阅侧 |
| `Activity` | `onPostResume()` | RESUME 唯一发布源，`LifecycleHooks` 发布事件，`RuleLifecycleManager` 消费后注册布局监听并应用规则 |
| `Activity` | `onDestroy()` | `LifecycleHooks` 发布 DESTROY 事件，`RuleLifecycleManager` 消费后清理监听器和 Activity 级缓存 |
| `Activity` | `dispatchKeyEvent(KeyEvent)` | 音量键控制编辑面板 |
| `View` | `dispatchTouchEvent(MotionEvent)` | 触摸交互（点击选择，编辑操作由工具栏处理） |
| `RecyclerView.Adapter` | `notifyDataSetChanged()` | 数据变更后重新应用规则 |
| `RecyclerView.Adapter` | `onViewRecycled(ViewHolder)` | View 回收时撤销所有已应用规则，防止缓存误命中（根因修复：消除信息流规则逐步吞噬元素） |
| `RecyclerView.Adapter` | `bindViewHolder(ViewHolder, int)` | item 绑定完成后快速应用可重复规则，减少动态列表闪烁 |
| `IClipboard.Stub` | `onTransact(int, Parcel, Parcel, int)` | system_server 中处理 XServiceManager 私有事务码（`_XPG/_XSM/_XST`） |

## 6.11 门面与稳定性

- **握手失败不装 Hook**：`AppInjector.inject()` 先经 `ServiceConnection.getDefault().awaitReady(2500ms)` 做 `descriptor + ServiceIdentity` 硬切，日志 sink 先经 `LogBridge.getDefault().installProcessLogging(pkg)` 安装，失败直接 `return`，避免半初始化状态污染宿主进程（含 view 树遍历、Recycler Hook 等副作用）。
- **核心 Hook 未就绪不装 runtime**：`HookRegistry.HookInstallReport.coreReady == false`（仅 `onCreate/onPostResume/onDestroy` 三项物理口径，不含 EventBus 注册状态）时跳过门面装配、`RuleManager` 与 `Observer`。
- **Recycler 三 Hook 分装**：`notifyDataSetChanged` / `bindViewHolder` / `onViewRecycled` 独立安装，ROM 缺一个其余仍工作；回调内异常仅记日志，不向宿主抛异常。
- **主进程过滤**：`processName != packageName` 的推送/WebView 进程直接 `skip non-main process`。

## 注入流程（v6.11 门面）

```
initZygote()
  └─ ModuleResources.init() — 反射 AssetManager.addAssetPath (替代已废弃 XModuleResources)

ModuleBootstrap.handleLoadPackage(lpparam)  [inject/ModuleBootstrap]
  ├─ 资源包 ID 0x7f 冲突检查 → 直接 reject
  ├─ !isFirstApplication → 仅 android 包打"初始化被跳过"日志，其余直接返回
  ├─ "android" & isFirstApplication (system_server)
  │    └─ ServiceBootstrapper.bootstrap()
  │        ├─ XServiceManager.setLogDelegate()
  │        ├─ XServiceManager.initForSystemServer() → boolean + getLastError()
  │        ├─ XServiceManager.registerService("godmode", RuleServiceServer::new) // IRuleService
  │        └─ XServiceManager.flushRegisteredServices() // 立即创建，解决延迟注册竞态
  │
  └─ 普通应用 → AppInjector.inject()
       ├─ packageName==processName 且 非 BlockList 校验（否则 skip）
       ├─ LogBridge.getDefault().installProcessLogging(pkg)
       │    + ServiceConnection.getDefault().awaitReady(2.5s)
       │    └─ 握手失败 → Logger.e "IPC handshake failed; skip hooks" 且不装任何业务 Hook
       ├─ HookRegistry.registerAll(switchProp) → HookInstallReport{coreReady}
       │    └─ coreReady==false（三项物理 Hook 缺一）→ 仅打日志，不装配门面/RuleManager/Observer
       ├─ HookRegistry.registerAll()  [inject/hooks/HookRegistry]
       │    ├─ ActivityCreateHook (onCreate → CREATE) + LifecycleHooks (onPostResume/onDestroy)
       │    │    └─ 不再注册 EventBus；coreReady 仅反映物理 Hook 状态
       │    ├─ DebugHooks (SystemProperties/DisplayProperties + 覆盖层抑制)
       │    ├─ TouchHook (View.dispatchTouchEvent → TouchEventHandler)
       │    ├─ KeyHook (Activity.dispatchKeyEvent → KeyEventHandler)
       │    └─ RecyclerAdapterHook(分装: notifyDataSetChanged / bindViewHolder / onViewRecycled)
       │         └─ 仅做拦截转译，token/匹配逻辑归 RecyclerBindingCoordinator；某个 ROM 缺少一个方法时其余仍安装
       ├─ 装配门面：assembleRepeatableGate + assembleRecyclerBindingPort(Port/Coordinator/Source)
       │    + assembleImagePickPort(ActivityResultHook → 属性面板)
       ├─ EventBus 注册订阅者（EditorOrchestrator 先于 RuleLifecycleManager）
       ├─ RuleManager.init(packageName) + ServiceConnection.addBinderDeathListener(clear edit)
       └─ ObserverCenter.getDefault().addObserver(packageName, ServiceObserver(RuleManager 回调))
            └─ 含 edit/ generation 对账（epoch + revision/generation 丢弃迟到事件）
```

## Hook 概览

| Hook | 拦截点 | 功能 |
|------|--------|------|
| **ActivityCreateHook** | `Activity.onCreate` | 注入模块资源并发布 CREATE 事件 |
| **LifecycleHooks** | `onPostResume` / `onDestroy` | Activity 生命周期事件发布到 EventBus（RESUME 唯一源为 `onPostResume`）；规则应用由 `RuleLifecycleManager` 消费事件完成 |
| **DebugHooks** | `SystemProperties.get` / `DisplayProperties.debug_layout` | 调试布局模式，显示视图边界 |
| **TouchHook** | `View.dispatchTouchEvent` | 触摸事件拦截，转发到编辑器交互系统 |
| **KeyHook** | `Activity.dispatchKeyEvent` | 音量键控制编辑面板和节点导航 |

> 每个 Hook 的详细实现和设计决策见 [Xposed注入详解](Xposed注入详解)。
