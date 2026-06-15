# 上帝模式Pro

> **Xposed-GodModePro** 是一个 LSPosed/Xposed 模块，允许你在任意 Android 应用中屏蔽或修改你不喜欢的 UI 元素，类似于 PC 端的 AdBlock。

## 基本信息

| 项目 | 值 |
|------|-----|
| 包名 | `com.viewblocker.jrsen`（兼容旧版） |
| 命名空间 | `com.kaisar.xposed.godmode` |
| 最低 SDK | Android 7.0 (API 24) |
| 目标 SDK | Android 15 (API 35) |
| 语言 | Java 8 |
| 许可证 | [查看 LICENSE](../LICENSE) |

## 功能特性

- ✅ **屏蔽控件** — 隐藏广告、弹窗、按钮等任何 View 元素
- ✅ **修改控件属性** — 调整大小、位置、透明度、文本内容、替换图片
- ✅ **信息流模式** — 在 RecyclerView/ListView 列表中批量操作同类元素
- ✅ **预览功能** — 屏蔽前预览效果
- ✅ **拖拽屏蔽** — 长按拖拽到取消区即可屏蔽
- ✅ **拖拽移动** — 修改模式下长按拖拽调整元素位置（16dp 网格吸附）
- ✅ **规则管理** — 查看、筛选、编辑、删除、备份/恢复规则
- ✅ **通知栏控制** — 通过通知或快捷磁贴切换编辑模式
- ✅ **音量键控制** — 音量键开关面板和导航元素
- ✅ **崩溃捕获** — 自动捕获崩溃并提示复制日志

## 禁用列表

系统自动跳过以下类型应用，防止误操作：

| 应用类型 | 说明 |
|----------|------|
| 桌面启动器 (Launcher) | 主屏幕应用 |
| 系统界面 (SystemUI) | 状态栏、导航栏等 |
| 输入法 (IME) | 键盘应用 |
| 上帝模式Pro 自身 | 模块自身 |
| 无 Activity 的应用 | 没有界面的后台应用 |

## 快速开始

### 1. 激活模块

在 LSPosed 管理器中勾选上帝模式Pro 模块，然后选择你想要控制的目标应用。**不需要**勾选系统框架。

### 2. 开启编辑模式

激活后打开目标应用，通过以下任一方式进入编辑模式：

- **通知栏**: 下拉通知栏，点击上帝模式的通知开关
- **快捷磁贴**: 下拉快捷设置面板，点击上帝模式磁贴

进入编辑模式后，应用界面会显示覆盖层和节点选择面板。

### 3. 屏蔽/修改元素

- 点击任意 UI 元素可选中它
- 使用面板按钮进行屏蔽或修改属性
- 长按后拖拽可快速屏蔽或移动元素

## 常见问题

### 模块不生效

**可能原因**:
1. 未在 LSPosed 中激活模块 — 请到 LSPosed 管理器勾选目标应用
2. 目标应用在禁用列表中（桌面/系统界面/输入法等）

**排查方式**:
- 查看模块日志：`logcat -s HookLauncher:D RuleServiceServer:I`
- 查看全部模块日志：`logcat -s GodModePro:D`（全局开关）
- 查看 system_server 日志文件：`/data/misc/godmode/godmodepro-system_server.log`（自动写入，各进程按进程名独立文件）
- 确认日志中有 `[GodModePro] injection complete for: com.example.app`

### 屏蔽后控件恢复

- 规则在 `Activity.onPostResume` 时应用 — 返回页面后自动生效
- 如果控件是动态加载的（RecyclerView/ViewPager），布局变化后会自动重新应用
- 图片修改可能无法保存和应用 — 请确认模块有存储权限

### IPC 通信失败

- 确认 Xposed 模块已正确注入 system_server
- 确认 XServiceManager 初始化成功：日志搜索 `XServiceManager inject success`
- 如果 `RuleServiceClient.getDefault()` 返回空，会自动 fallback 到 `IGodModeManager.Default`

### 备份与恢复

- **备份**: 规则列表页 → 菜单 → 备份规则（生成 .gzip 文件）
- **恢复**: 设置页 → 恢复规则 → 选择 .gzip 文件
- 备份包含截图和修改图片，恢复后立即生效

更多问题请参见 [UI与开发指南](UI与开发指南)。

---

> 项目地址: [https://github.com/firesahc/Xposed-GodMode-Pro](https://github.com/firesahc/Xposed-GodMode-Pro)
