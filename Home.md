# 上帝模式Pro Wiki

> **Xposed-GodModePro** — 一个 LSPosed/Xposed 模块，允许你在任意 Android 应用中屏蔽或修改你不喜欢的 UI 元素，类似于 PC 端的 AdBlock。

---

## 📖 文档索引

### 入门与使用

| 页面 | 说明 |
|------|------|
| [入门指南](入门指南) | 项目信息、功能特性、快速开始、常见问题 |
| [UI与开发指南](UI与开发指南) | UI 界面说明、安全权限、构建开发、日志系统 |

### 架构与原理

| 页面 | 说明 |
|------|------|
| [架构概览](架构概览) | 模块依赖关系、进程架构图、组件职责 |
| [Hook清单](Hook清单) | Xposed 钩子注入点总览、注入流程 |
| [Xposed注入详解](Xposed注入详解) | 注入层完整分析：initZygote、handleLoadPackage 分流、六大 Hook、Property 响应式链、ViewController 管线 |
| [IPC与持久化](IPC与持久化) | AIDL 接口设计、RuleServiceServer、RuleRepository（RuleCache + RuleStore）、持久化方案 |
| [XServiceManager详解](XServiceManager详解) | 系统服务注入框架：system_server 常驻服务、clipboard 私有事务桥、魔法事务码 |

### 引擎与工具

| 页面 | 说明 |
|------|------|
| [规则引擎](规则引擎) | 规则模型 (RuleFields/MatchSpec/ActionSpec)、匹配系统 (CompositeMatcher)、执行系统 (RemoveApplier/ModifyApplier)、事件总线基础设施 (EventBus/@Subscribe) |
| [引擎工具类](引擎工具类) | Logger、TextMatcher、ThreadPools、GmConstants 四个工具，以及 app 层 FileUtils/ZipUtils 等工具边界 |
| [编辑器交互系统](编辑器交互系统) | 触摸事件过滤、工具栏屏蔽、统一属性修改事务、NodeSelectorPanel、PropertyEditorPanel、粒子动画 |

---

## 快速链接

- **项目主页**: [github.com/firesahc/Xposed-GodMode-Pro](https://github.com/firesahc/Xposed-GodMode-Pro)
- **问题反馈**: [GitHub Issues](https://github.com/firesahc/Xposed-GodMode-Pro/issues)
- **许可证**: [查看 LICENSE](../LICENSE)

> 初次使用？请从 [入门指南](入门指南) 开始。
