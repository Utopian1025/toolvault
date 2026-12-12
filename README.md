# ToolVault

**常用资料，随手找到；重复工作，批量处理。**

面向审计与财务日常工作的 Windows 桌面工具箱。0.6.1 新增收藏圆盘，支持打开收藏、移动或复制单个文件。工具箱包含玻璃风格工作台、超级收藏夹和任务进度浮窗，保留批量压缩、转 PDF、表格拆分，并新增资料清单。

[下载 0.6.1](https://github.com/Utopian1025/toolvault/releases/tag/v0.6.1) · [版本说明](RELEASE_NOTES.md)

![ToolVault 超级收藏夹：多级收藏夹、搜索和不同类型的收藏](assets/favorites-workspace.png)

*界面图使用合成示例数据，并保留“设计预览”标识。首次安装从空收藏开始，不会加入图中的客户、文件或网址。*

## 可以做什么

- **超级收藏夹**：收藏表格、文档、网页、目录、图片、应用和文本片段。支持多级收藏夹、名称／路径／标签搜索、类型筛选、置顶、最近打开、批量添加和 JSON 备份。
- **批处理工具**：批量压缩文件夹、转 PDF、表格拆分，以及导出资料清单。四个工具目前通过独立的兼容窗口使用。
- **任务进度卡**：在任务栏上方查看真实进度，展开详情、返回工具或请求停止。关闭卡片只隐藏提示，不会停止任务。
- **快速调用**：可选资源管理器右键入口、命令行和全局快捷键。提供 Quicker 调用说明，尚未提供独立动作包。

| 紧凑进度卡 | 展开任务详情 |
| --- | --- |
| ![紧凑进度卡](assets/progress-compact.png) | ![展开进度卡](assets/progress-expanded.png) |

*进度卡同样使用合成示例。实际计数来自正在执行的任务；总量未知时不显示百分比。*

## 下载与启动

| 文件 | 用途 |
| --- | --- |
| [ToolVault-Setup-0.6.1-windows-x64.exe](https://github.com/Utopian1025/toolvault/releases/download/v0.6.1/ToolVault-Setup-0.6.1-windows-x64.exe) | 推荐安装版，安装到当前用户，可选桌面快捷方式和右键入口。 |
| [ToolVault-0.6.1-windows-x64.zip](https://github.com/Utopian1025/toolvault/releases/download/v0.6.1/ToolVault-0.6.1-windows-x64.zip) | 便携版，完整解压后运行其中的 `ToolVault.exe`，保持整个目录完整。 |
| [ToolVault_快速使用指南.docx](https://github.com/Utopian1025/toolvault/releases/download/v0.6.1/ToolVault_%E5%BF%AB%E9%80%9F%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.docx) | 详细操作、工具参数和快捷调用说明。 |
| [SHA256SUMS.txt](https://github.com/Utopian1025/toolvault/releases/download/v0.6.1/SHA256SUMS.txt) | 下载文件的 SHA256 校验值。 |

请下载上表的安装包或便携包；GitHub 自动生成的 **Source code** 压缩包不是可运行的软件。

首次打开后，点击“添加收藏”或按 `Ctrl+D` 加入常用资料，按 `Ctrl+K` 搜索。在设置中选择并启用全局快捷键后，可在 ToolVault 运行期间唤出收藏圆盘。默认为 `Ctrl+Alt+空格`，被占用时可改选 `Ctrl+Alt+Shift+空格` 或 `Ctrl+Shift+F10`。

收藏信息保存在本机。删除收藏只移除入口，不删除原始文件；移动原文件后，可编辑收藏并重新定位。

## 环境与兼容范围

- 面向 **Windows 11 x64**，需要 Microsoft Edge WebView2 Runtime；安装版在缺失时引导安装，下载运行时可能需要联网。
- Office 文档转 PDF 需要本机对应的 Microsoft Office 或 WPS。不同版本、企业共享盘及全部显示缩放组合尚未全部覆盖。
- 工作台最小客户区为 **640 × 480**；窄窗口会调整导航和内容布局。原有批处理工具保留各自的兼容界面。
- 拆表不支持旧版 `.xls`；`.xlsm` 输出为 `.xlsx`，不保留宏。公式缓存与引用等限制见[版本说明](RELEASE_NOTES.md)。
- 当前安装包未进行代码签名，Windows 可能显示未知发布者。可用发布页的 `SHA256SUMS.txt` 核对下载文件。

## 收藏圆盘

在超级收藏夹按 Alt+Q，点击收藏或从圆心拖向目标。按 Ctrl+K 搜索，Esc 返回。启用右键菜单后，右键单个文件选择“ToolVault · 放入收藏位置”。默认移动，按住 Ctrl 选目标可复制，最终以确认页为准。目标必须是真实文件夹，遇同名文件会停止。

Quicker 启动 ToolVault.exe 时传入 `--quick` 打开圆盘，传入 `--quick --input "完整文件路径"` 归档选中的文件。

## 反馈

在 [Issues](https://github.com/Utopian1025/toolvault/issues) 提供应用版本、Windows 版本、复现步骤及错误信息。涉及客户资料时，请使用脱敏样例。

本仓库用于公开发布安装附件、使用说明和版本记录，不包含应用源码。
