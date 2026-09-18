# UI 与开发指南

> **版本与权威性：** 本页反映 **v6.10.x** 的 UI 与构建。旧版 v6.8.0 为事后总结，现行规范以主仓库 [`docs/`](https://github.com/firesahc/Xposed-GodMode-Pro/tree/main/docs) 为准。

## UI 界面

### 主设置界面

```
SettingsActivity
  ├── Toolbar — 标题栏 + 导航
  └── NavHostFragment — Navigation Component
       ├── GeneralPreferenceFragment — 通用设置（主开关、应用规则列表）
       ├── SettingsFragment — 设置（日志级别、隐藏图标、备份恢复、工具栏自定义）
       ├── GuideFragment — 操作指南
       ├── AboutFragment — 关于页面
       ├── RuleRecordListFragment — 规则列表（RecyclerView + 筛选）
       ├── RuleRecordDetailsContainerFragment — 规则详情容器
       └── RuleRecordDetailsFragment — 规则详情（Preference 界面）
```

#### 页面导航结构

```
SettingsActivity
  │
  ├── GeneralPreferenceFragment
  │     ├── 编辑模式主开关
  │     ├── 应用规则列表（点击进入 RuleRecordListFragment）
  │     └── 快速操作
  │
  ├── SettingsFragment
  │     ├── 日志级别设置
  │     ├── 隐藏桌面图标
  │     ├── 备份规则（导出 .gzip）
  │     ├── 恢复规则（导入 .gzip）
  │     ├── 保存所有规则
  │     └── 工具栏自定义
  │
  ├── GuideFragment — 使用说明
   ├── AboutFragment — 版本信息 (v6.11.0, versionCode = git 提交数, fingerprint = iruleservice-61000-fd-mutate-v3)
  │
  ├── RuleRecordListFragment
  │     ├── RecyclerView 展示规则列表
  │     ├── 筛选和搜索
  │     └── 长按编辑 / 滑动删除
  │
  └── RuleRecordDetailsFragment
        ├── Preference 风格详情
        ├── 图片预览（有预览图时置顶显示，通过 ImageViewPreference 实现）
        └── 规则属性编辑（别名、可见方式）
```

#### ImageViewPreference 预览图组件

`ImageViewPreference` 是一个自定义 Preference 组件，用于在规则详情页顶部展示控件截图。

**布局（`preference_widget_image.xml`）：**

- `ConstraintLayout` + `ImageView`，宽撑满父容器，高自适应
- `adjustViewBounds="true"` 确保图片保持原始宽高比

**渲染流程：**

```
onCreatePreferences() [主线程]
  ├─ reserveImagePlaceholder()
  │   ├─ openImageFileDescriptor()  ← Binder IPC，读文件
  │   ├─ inJustDecodeBounds         ← 仅解析图片头，不解码全图
  │   └─ reserveHeight(height)      ← 设占位高度，抢在 View 绑定前
  │
  ├─ loadRuleImage() [后台线程]
  │   └─ decodeFileDescriptor()     ← 解码完整 Bitmap
  │   └─ displayBitmap(bitmap, height)  ← 原子操作：设置图片 + 固定高度
  │
  └─ onCreatePreferences 结束

首次 onBindViewHolder:
  → mPlaceholderHeight 已就位 → ImageView 从首次渲染就有正确高度
  → 下方文字字段从一开始就排在对的位置，零跳变
```

**关键设计：** 同步解码图片尺寸（仅文件头，< 10ms）-> 预留精确占位高度 -> 异步加载完整 Bitmap -> 一次性 `notifyChanged` 设置到位。三步配合根除"图片加载完成 → 布局跳变"的问题。

**无预览图时：** `RuleRecordDetailsFragment.onCreatePreferences()` 中检查 `imagePath` 为空时直接 `setVisible(false)`，不占用任何空间。

### 快捷控制

| 方式 | 组件 | 说明 |
|------|------|------|
| 通知栏 | `NotificationService` | 前台 Service，显示编辑开关通知，点击切换编辑模式 |
| 快捷磁贴 | `QuickSettingsService` | `TileService` 实现，下拉快捷面板一键切换编辑模式 |

#### NotificationService

作为前台服务运行，在通知栏常驻一个编辑模式开关。用户点击通知可快速启用/禁用编辑模式，无需进入设置界面。

#### QuickSettingsService

通过 Android 快捷设置磁贴提供一键切换。需要用户手动将磁贴添加到下拉快捷面板中，之后即可一键开关编辑模式。

### 资源文件

| 资源类别 | 配置 | 说明 |
|----------|------|------|
| **多语言** | `values/` (中文默认), `values-en/` | 中文和英文 |
| **主题** | `values/` (亮色), `values-night/` (暗色) | Material Design 3 主题 |
| **Android 版本适配** | `values/`, `values-night/` | 当前最低版本为 Android 10，旧版 v23 资源已合并到基础资源 |

---

## 安全与权限

### 权限声明

| 权限 | 用途 |
|------|------|
| `INTERNET` | 项目链接和在线功能 |
| `WRITE_EXTERNAL_STORAGE` | 日志导出（`maxSdkVersion=32`，Android 13+ 不再需要） |
| `QUERY_ALL_PACKAGES` | 查询已安装应用列表，用于在应用选择器中展示 |
| `POST_NOTIFICATIONS` | 通知栏控制（Android 13+ 需动态申请） |
| `FOREGROUND_SERVICE` | 前台通知服务，保持通知常驻 |

### 安全措施

| 措施 | 说明 |
|------|------|
| **UID 校验** | `PermissionEnforcer` 校验 IPC 调用方身份，`Binder.getCallingUid()` 不可伪造 |
| **进程隔离** | 非 system_server 进程无法注册系统服务 |
| **路径限制** | `getCanonicalPath()` 精确验证图片文件必须等于 `/data/misc/godmode/` 或位于其子路径下，防止前缀路径绕过 |
| **备份恢复路径校验** | `ZipUtils.uncompress()` 解压时防 Zip Slip，`RuleBackupManager.resolveRestoredFile()` 恢复时再次校验图片必须位于临时恢复目录内 |
| **文件大小限制** | 图片文件不超过 5MB |
| **应用阻断** | `BlockListChecker` 自动跳过系统界面、桌面、输入法等关键应用 |
| **资源包 ID 冲突** | 拒绝目标应用使用 `0x7f` 冲突包 ID（GodModePro 使用 `0x95`） |
| **原子写入** | tmp → rename 防止数据损坏 |
| **JSON 校验** | 反序列化异常时自动删除损坏的规则文件 |

#### BlockListChecker

自动跳过以下类型的应用，防止误操作导致系统异常：
- 系统界面 (SystemUI)
- 桌面启动器 (Launcher)
- 输入法 (IME)
- 其他配置的禁用列表

---

## 构建与开发

### 构建要求

| 工具 | 版本要求 |
|------|----------|
| **Android Studio** | Hedgehog (2023.x) 或更新版本 |
| **Gradle** | 8.4+ |
| **JDK** | 17+ |
| **Android SDK** | API 35 (compileSdk / targetSdkVersion) |
| **minSdkVersion** | API 29 (Android 10) |

### 当前版本（6.11.0 基线）

```
versionCode: git rev-list --count HEAD 单调递增（不手工维护）
versionName: 6.11.0 基线
  - HEAD 恰落 v6.11.0 tag 且工作区干净 → 纯净发行版（无后缀）
  - 其余 → 自动追加 -dev-yyyyMMdd.HHmm
  例：v6.11.0-dev-20250901.1030
contractFingerprint: iruleservice-61000-fd-mutate-v3（自 6.10 未变）
protocolVersion: 61000 （与 6.9 冻结线硬切，不兼容旧 IGM）
```

> 6.10 已删旧 `IGodModeManager`/`IObserver`，同为 61000 但指纹不匹配需重启 system_server。

### 模块构建

项目包含三个 Gradle 模块，app 模块内部采用六层包架构：

```
Xposed-GodModePro/
├── app/                   # Xposed 模块主工程（AIDL + 注入 + IPC + 编辑器UI）
│   └── com.kaisar.xposed.godmode/
│       ├── backup/        # 规则备份/恢复
│       ├── control/       # system_server 控制层：AIDL 服务端、权限、日志、观察者、规则仓库
│       ├── editor/        # 编辑器交互系统：面板、手势、遮罩、动画、规则工厂、保存器
│       ├── inject/        # Xposed 注入层：入口、Hook、生命周期
│       ├── ipc/           # IPC 通信层：AIDL 客户端/服务端、观察者
│       ├── orchestrator/  # 编排层：规则生命周期协调、视图分发、应用级事件 DTO
│       ├── ui/            # 表现层：设置界面、导航、规则列表
│       └── util/          # 通用工具
├── engine/                # 规则引擎库（规则契约/映射 + 匹配器 + 执行器 + EventBus 基础设施 + 工具）
└── libxservicemanager/    # 系统服务注入框架（clipboard 私有事务桥）
```

> `editor/rule/` 存放 `RuleRecordFactory` 与 `ViewSnapshot`，`editor/runtime/` 存放 `ModifySaveCoordinator`，`editor/IRuleEditor` + `RuleEditorClient` 作为编辑器到 Binder IPC 的适配层；`orchestrator/event/` 存放 `ActivityLifecycleEvent`、`RulesChangedEvent` 等 app 层事件 DTO。engine 的 `event/` 只保留通用 EventBus 与 `@Subscribe`。

构建命令：

```bash
# 完整构建（所有模块）
./gradlew assembleRelease

# 单独构建各模块
./gradlew :app:assembleRelease
./gradlew :engine:assembleRelease
./gradlew :libxservicemanager:assembleRelease
```

### 依赖项

| 依赖 | 用途 |
|------|------|
| `AndroidX AppCompat` | UI 兼容（当前最低 API 29） |
| `AndroidX Preference` | 设置界面框架 |
| `AndroidX Navigation` | 页面导航（Fragment 切换） |
| `AndroidX ConstraintLayout` | 布局 |
| `AndroidX ViewPager2` | 图片预览翻页 |
| `AndroidX Fragment` | Fragment 支持 |
| `Material Components` | Material Design 3 组件 |
| `Gson` | JSON 序列化/反序列化 |
| `Glide` | 图片加载和缓存 |
| `RikkaX Insets` | 窗口边距适配（刘海屏/导航栏） |
| `Xposed Framework API` | Xposed 钩子框架（API 89，`xposed-api-89.jar`） |

### 资源包 ID

项目使用自定义资源包 ID `0x95`，通过 `--allow-reserved-package-id` 和 `--package-id` 参数指定，避免与目标应用的资源 ID (通常为 `0x7f`) 冲突。

```gradle
android {
    androidResources {
        additionalParameters("--allow-reserved-package-id", "--package-id", "0x95")
    }
}
```

### Gradle 配置

**gradle.properties:**

```properties
org.gradle.jvmargs=-Xmx1536m -Dfile.encoding=UTF-8
android.useAndroidX=true
android.enableJetifier=false
android.overridePathCheck=true
android.suppressUnsupportedCompileSdk=35
```

**settings.gradle** 使用阿里云镜像加速依赖下载：

```groovy
pluginManagement {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/google' }
        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://maven.aliyun.com/repository/central' }
        gradlePluginPortal()
        mavenCentral()
        google()
    }
}
```

### 开发要点

#### 添加新规则类型（6.10 ADR-0001 约束）

> **禁止新增"便捷字段"绕过 wire：** 新字段先归入 `MatchSpec`/`RuleEffect`/`RuleSlotKey` 之一，`RuleRecord` 仅作扁平兼容聚合。

1. **`MatchSpec` / `RuleEffect.WireValues`** — 新增 getter/builder 字段（`engine/rule/`）
2. **`RuleRecord.RecordTypeAdapter` + `RuleRecord(Parcel)`** — 新增扁平 JSON 键与 Parcel 槽位（保持旧顺序展开，不暴露嵌套）
3. **`RuleSlotKey` / `RuleDiff` / `AppliedState` 等运行时** — 按需更新“有效语义”比较（`hasSameRuntimeSemantics` 而非 `equals`）
4. **`CompositeMatcher` / `RemoveApplier` / `ModifyApplier`** — 匹配或执行语义
5. **Golden 测试** — `RuleRecord` JSON/ Parcel/ ZIP V1 往返 + `effect/ match` 分离测试（`RuleEffectTest`/`MatchSpecTest`/`RuleSlotKeyTest`）

> v6.10 不迁移数据、不引入 `RuleDocument/TargetPlan/ActionPlan/RuleId` 等新模型，字段变更必须保持旧归档可在新版完整反序列化。

#### 新增 IPC 方法（6.10 IRuleService 单合同）

新合同为硬切，不再增量加方法。如需演进：

1. ** bump `PROTOCOL_VERSION` + `CONTRACT_FINGERPRINT`** — `RuleServiceContract` 唯一指纹（如 `iruleservice-61000-fd-mutate-v4`）
2. **`IRuleService.aidl` + 关联 `*Parcel.java`** — 新增 transaction 与 parcel，保持旧 transaction 不语义变更
3. **`RuleServiceServer` + `OperationLeaseController/Coordinator`** — 新增 `OP_*` 互斥与权限判定
4. **`ServiceConnection` + `ServiceDiagnostic`** — 握手、诊断与 `REBOOT_REQUIRED` 感知（6.10 时为 `RuleServiceClient`，6.11 起拆为 `ServiceConnection` 等职责门面真单例）
5. **`scripts/verify-stabilization.ps1` 门禁 + 模拟器/真机验证** — JVM / AndroidTest / 注入 / Binder death / Recycler 等独立证据

---

## 常见问题

### 模块不生效

**可能原因:**

1. 未在 LSPosed 中激活模块 — 请到 LSPosed 管理器勾选目标应用
2. 目标应用在不支持列表（桌面、系统界面、输入法等被 `BlockListChecker` 拦截）

**排查方式:**

```bash
# 查看模块核心日志
logcat -s ModuleBootstrap:D RuleServiceServer:I

# 查看全部模块日志（全局开关）
logcat -s GodModePro:D

# 查看统一日志文件
cat /data/misc/godmode/godmodepro.log

# 确认注入成功
logcat -s ModuleBootstrap:D | grep "injection complete"
```

成功注入的日志标志：`[GodModePro] injection complete for: com.example.app`

### 屏蔽后控件恢复

- 规则在 `Activity.onPostResume()` 时自动应用，返回页面后立即生效
- 动态加载的控件（RecyclerView、ViewPager），布局变化后自动重新应用规则
- 图片修改可能无法保存或应用，请确认模块拥有必要的存储权限

### 无法屏蔽悬浮窗控件

- 当前版本不支持屏蔽系统窗口类型（如悬浮窗）中的控件
- `EditorOrchestrator.isEditableWindow()` 会过滤掉系统窗口，只处理应用内窗口

### 崩溃问题

- 崩溃由 `CrashHandler` 自动捕获，详细信息写入日志
- 下次启动时会弹出对话框显示崩溃信息
- 可复制日志内容反馈给开发者
- 如果频繁崩溃，请尝试清空对应应用的规则数据

### IPC 通信失败

- 确认 `XServiceManager` 已在 system_server 安装桥（日志搜索 `clipboard transaction bridge installed`）
- 如果 `ServiceConnection.getDefault()` 无法连接服务，会记录连接错误并使用安全默认值

### 备份与恢复

| 操作 | 位置 | 说明 |
|------|------|------|
| **备份** | 规则列表页 → 菜单 → 备份规则 | 生成 `.gzip` 文件，包含截图和修改图片 |
| **恢复** | 设置页 → 恢复规则 | 选择 `.gzip` 文件；先校验并保存修改图，再通过 `writeRule(rule, snapshot)` 一次写入完整规则 |
| **批量导出** | 设置 → 保存所有规则 | 一键导出所有应用的规则 |

恢复流程会对 ZIP 条目和 manifest 中的图片名做两层 canonical path 校验。主图交给服务端 `writeRule()` 保存，避免重复保存孤儿文件；修改图先通过 `saveImageFile()` 入库，再把新路径组装回同一条规则，避免主图与修改图异步写入顺序不一致。

---

## 日志系统

项目使用自有的 `Logger` 日志工具类（位于 `engine/.../engine/util/Logger.java`），替代 `XposedBridge.log` 和零散 `android.util.Log` 调用。Logger 的完整实现细节见 [引擎工具类](引擎工具类)。

### 日志架构

```
日志调用                             logcat TAG         写入 godmodepro.log
────────────────────────────────────────────────────────────────────────
Logger.d/w/e(TAG, msg)            类名 ✅               ✅
mLogger.d/w/e(msg)                 实例名 ✅             ✅
XServiceManager → sLog.x(TAG, msg) XServiceManager ✅   ✅ (通过 LogDelegate)
Logger.logcat* / 内部错误            GodModePro/类名      ❌ (防递归)
```

### 日志过滤

每个类使用独立类名作为 logcat TAG，支持精确过滤：

```bash
# 查看特定类的 DEBUG 级别日志
logcat -s ModuleBootstrap:D

# 查看所有 GodModePro 模块日志（GodModePro 为全局开关）
logcat -s GodModePro:D

# 组合过滤多个类
logcat -s ModuleBootstrap:D RuleServiceServer:I
```

`Logger.isLoggable()` 实现：

```java
Log.isLoggable("GodModePro", level) || Log.isLoggable(tag, level)
```

设置 `GodModePro` 的日志级别等于打开全局开关，设置单个类名则精确控制。

### 统一文件日志（v6.8+）

GodModePro 采用**统一日志架构**——所有进程的日志最终写入 system_server 中的同一个文件 `/data/misc/godmode/godmodepro.log`，由 `GodModeProLog`（位于 `control/` 包）管理：

```
日志流程:
  目标 App 进程:
    Logger.d/i/w/e(TAG, msg)
      → Logger.dispatch(level, tag, msg)        // 通过 ThreadPools.IO 异步派发
        → Writer                                  // Logger.setWriter() 注入
    → LogBridge.getDefault().forwardLog()        // IPC Binder → system_server
             → RuleServiceServer.log()
               → GodModeProLog.write()               // 写入统一文件

  system_server 进程:
    Logger.d/i/w/e(TAG, msg)
      → Logger.dispatch(level, tag, msg)
        → Writer (Lambda: GodModeProLog.write 直调)
          → GodModeProLog.write()                   // 同进程直写统一文件
```

```
/data/misc/godmode/
└── godmodepro.log                               # 唯一日志文件（所有进程）
└── godmodepro.log.bak                           # 轮转备份（超出 2MB 后重命名）
```

| 进程 | 写入方式 | 路径 |
|------|----------|------|
| system_server | `GodModeProLog.write()` 同进程直写 | `/data/misc/godmode/godmodepro.log` |
| 目标 App 进程 | `LogBridge.getDefault().forwardLog()` → AIDL `log(...)` → `GodModeProLog.write()` | 同上 |
| GodModePro UI | `LogBridge.getDefault().forwardLog()` → AIDL `log(...)` → `GodModeProLog.write()` | 同上 |

**目录与权限:** 首次写入时自动创建 `/data/misc/godmode/`：
- 目录设为 owner 可读 + 世界可写/可执行（跨 UID 共享目录创建文件需要）
- 日志轮转使用 `renameTo()` 备份旧文件为新 `.bak` 文件

**日志格式:** `MM-dd HH:mm:ss.SSS PID D/TAG: [packageName] message`

```
示例:
06-14 10:30:45.123 1234 I/RuleServiceServer: [system_server] GMMService started
06-14 10:30:46.456 5678 I/ModuleBootstrap: [com.coolapk.market] inject into app
06-14 10:30:46.790 5678 I/RecyclerAdapterHook: [com.coolapk.market] RecyclerView adapter hooks installed
```

**轮转策略:** 2MB 自动滚动，仅保留 1 份 `.bak` 备份，`AtomicBoolean.compareAndSet` 防重入锁。

### 关键 TAG 列表

| TAG | 来源类 |
|-----|--------|
| `GodModePro` | Logger.java 内部（仅基础设施日志，约 5 条） |
| `XServiceManager` | XServiceManager 直调 |
| `RuleBackupManager` | 规则备份/恢复（`backup/`） |
| `BlockHandler` | 屏蔽操作 |
| `BlockListChecker` | 禁用列表检查 |
| `Clipboard` | 剪贴板工具 |
| `CrashHandler` | 崩溃捕获 |
| `DebugHooks` | 调试布局模式 |
| `EditModeController` | 编辑模式控制 |
| `EditModeSnapshot` | 编辑态单快照（6.11+，QS/通知经此读取，不再各拼 available 谓词） |
| `EditorOrchestrator` | 编辑器编排 |
| `EventBus` | 事件总线 |
| `FileUtils` | 文件工具（`app/util/`） |
| `ModuleBootstrap` | Xposed 主入口 |
| `LifecycleHooks` | Activity 生命周期 Hook（发布事件） |
| `RuleLifecycleManager` | 规则生命周期管理器（消费事件） |
| `ModifyApplier` | 修改执行器 |
| `ModuleResources` | 模块资源管理 |
| `ObserverRegistry` | 观察者注册表 |
| `PreviewHandler` | 预览处理器 |
| `PropertyEditorPanel` | 属性编辑面板 |
| `BlockHandler` | 工具栏屏蔽操作 |
| `RuleRepository` | 规则仓库（RuleCache + RuleStore） |
| `RuleRecordDetailsFragment` | 规则详情页 |
| `RuleRecordFactory` | 规则工厂（`editor/rule/`） |
| `RuleRecordListFragment` | 规则列表页 |
| `ServiceConnection` / `RuleReader` / `ObserverCenter` / `LogBridge` | IPC 职责门面真单例群（6.10 时合为 `RuleServiceClient`，6.11 起按连接、读、订阅、日志拆分） |
| `RuleServiceServer` | AIDL 服务端 |
| `SettingsFragment` | 设置界面 |
| `SharedViewModel` | 共享 ViewModel |
| `ToolbarPrefsManager` | 工具栏偏好（SettingsFragment 复用其解析，6.11 起单实现） |
| `ViewController` | 视图分发器 |
| `ViewCompat` | View 兼容工具 |
| `ViewSnapshot` | 修改规则原始状态快照（`editor/rule/`） |
