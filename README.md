# Sophia（索菲亚）

> 一款为现代 Windows 桌面体验打造的开放中文输入法。
>
> [下载（Releases）](https://github.com/2004juhuatai/sophia-ime/releases) · [更新记录](https://github.com/2004juhuatai/sophia-ime/releases) · [问题反馈](https://github.com/2004juhuatai/sophia-ime/issues) · [Telegram 社区](https://t.me/snowysophia) · [开源许可协议](https://github.com/metasequoiaime/MSIME-Windows/blob/main/LICENSE) · [隐私政策](https://github.com/metasequoiaime/MSIME-Windows/blob/main/PRIVACY.md)

---

## 简介

Sophia 是一款面向 Windows 10 / Windows 11 的**开源中文拼音输入法**，采用纯 TSF（文本服务框架）方案。它基于开源项目**水杉输入法（Metasequoia IME，MSIME-Windows）**开发，并在此基础上形成了自己的产品定位与界面标识——在设置程序中以 “Sophia / SOPHIA” 呈现。

Sophia 最大的特点，是在**中文候选列表中，为每一个中文候选项附带对应的英文辅助信息**：英文释义、词性和可靠的英式（UK）音标（IPA）。它希望让用户在打字的同时，顺手看到这个词用英文怎么说、怎么读，而不必切换窗口去查词典。

## 定位与主要功能

Sophia 的定位是**带英文辅助显示的中文拼音输入法**，而不是翻译软件，也不是多语言输入法。它的核心能力包括：

- **中文拼音输入**：支持全拼，并提供双拼（含“小鹤双拼”等方案）与五笔等输入方案选项。
- **纵向候选列表**：中文候选以纵向排列，方便逐项浏览与选择（上下键选择、左右键移动文本光标）。
- **逐候选英文辅助**：每个中文候选行独立显示该候选对应的英文释义、词性与 UK IPA（详见下文）。
- **只提交中文**：选中候选后，上屏的只有中文；英文释义、词性与音标仅作辅助显示，不会进入你的文本。
- **界面语言**：设置界面提供中文、英文、俄语、西班牙语四种界面语言选项（这是界面显示语言，不代表支持相应语言的输入）。
- **设置与反馈**：设置程序中包含“关于”“帮助与反馈”等页面，可跳转到官网、许可协议、隐私政策与 Telegram 社区。

设置中还能看到词库、皮肤、快捷键、云候选等条目，这些来自水杉输入法的继承能力，其具体可用范围与支持状态**待核实**，不作为当前的核心产品承诺。

## 中文输入与英文辅助功能

### 中文输入

输入拼音（例如 `bianzhi`）后，候选窗口会以纵向列表给出中文候选。你可以用数字键或上下键选择，选中后只上屏中文。输入方案（全拼 / 双拼 / 五笔）可在“设置 → 输入”中切换。

### 英文辅助（中文候选的附加展示）

在每个中文候选行的右侧，Sophia 会显示与该候选对应的辅助信息，例如：

```text
1 编制   v. construct
2 编织   /twˈɪst/  n. twist
3 变质   /tˈɜːn/  v. turn
4 贬值   /diːvˈæljuː/  v. devalue
```

关于英文辅助，有几点需要如实说明：

- **逐候选独立显示**：每一行显示的是**它自己**对应的英文释义 / 词性 / 音标；切换高亮候选不会改变其他行的辅助内容。
- **数据以可靠为先**：音标取自可靠的英式（UK）发音数据；没有可靠数据时该字段**留空**，不使用美式音标兜底，也不由 AI 编造。释义、词性与音标是彼此独立的字段，缺少音标不会影响可靠释义的显示。
- **辅助不参与提交**：英文释义、词性和音标始终只是“看”的信息，**不会被输入到你的文档里**。
- **英文输入**：Sophia 保留正常的英文键盘输入能力；按设计，英文输入状态下不显示中文与音标辅助。该行为的代码逻辑已实现，但真机上的完整隔离效果**待核实**。

> 需要说明的是，辅助信息的覆盖并非 100%：只有词库中存在对应关联数据的候选才会显示英文释义 / 词性 / 音标，其余候选保持留空。关联数据的准确性与覆盖率仍在持续完善中。

## 软件界面截图

下列截图来自本地验证环境，展示 Sophia 的候选输入、设置与关于 / 反馈界面。仓库内相应文件位于 `docs/screenshots/` 目录。

| 界面 | 仓库内相对路径 | 说明 |
| --- | --- | --- |
| 中文候选与英文辅助 | `docs/screenshots/01-candidates-english-aux.png` | 纵向中文候选，逐行显示英文释义 / 词性 / UK IPA |
| 设置 · 输入 | `docs/screenshots/02-settings-input.png` | 输入方案、界面语言、双拼方案等选项 |
| 关于 | `docs/screenshots/03-about.png` | 名称标识、当前版本、许可协议与隐私政策入口，以及帮助与反馈区 |
| 帮助与反馈 | `docs/screenshots/04-support-feedback.png` | 中文反馈卡片与 Telegram 社区卡片 |

## 当前项目状态

- 官方仓库已创建并公开：[2004juhuatai/sophia-ime](https://github.com/2004juhuatai/sophia-ime)。
- 项目目前处于**开发与验证阶段**：核心的中文输入与逐候选英文辅助功能已在本地构建及隔离环境中验证；安装包签名、部分第三方数据与素材的再分发授权、隐私政策适配等合规事项仍在核实中。
- 截至本次更新，**尚无经确认可公开下载的正式稳定版本**；可下载文件、具体版本号与发布时间**待核实**。设置“关于”页显示的 `v0.7.1` 为沿用水杉上游的版本标识，不代表 Sophia 的正式发布版本。
- 请勿将开发 / 测试构建当作已正式发布的稳定产品。

## 下载入口

- **Releases（安装包下载）**：<https://github.com/2004juhuatai/sophia-ime/releases>

当前是否有可下载的安装包、以及安装包的完整性与签名情况**待核实**，请以 Releases 页面的实际说明为准。安装通常需要 Microsoft Visual C++ 2015–2022 Redistributable（x64）。

## 历史版本与更新记录入口

- **版本与更新记录**：<https://github.com/2004juhuatai/sophia-ime/releases>

各版本的发布说明与变更记录统一在 Releases 页面查看；若仓库另行提供 CHANGELOG，请以仓库内文件为准（当前状态**待核实**）。

## 社区与问题反馈

- **Telegram 社区**：<https://t.me/snowysophia> —— 加入 Sophia 社区，分享使用体验、讨论建议并获取动态。
- **问题反馈（Issues）**：<https://github.com/2004juhuatai/sophia-ime/issues> —— 遇到 Bug、有功能建议或需要咨询，欢迎在此提交。

提交问题时，建议附上系统版本、Sophia 版本、复现步骤与相关截图 / 日志，并注意不要包含 API Key、密码等敏感信息。

## 开源许可与隐私政策

Sophia **基于水杉输入法（Metasequoia IME，MSIME-Windows）开发**。按照原作者的要求以及 GPL-3.0 开源协议，Sophia 保留上游项目的许可证与隐私政策，未对其做删除或弱化：

- **开源许可协议（GPL-3.0）**：<https://github.com/metasequoiaime/MSIME-Windows/blob/main/LICENSE>
- **隐私政策**：<https://github.com/metasequoiaime/MSIME-Windows/blob/main/PRIVACY.md>

Sophia 自身修改部分同样遵循开源方式提供。涉及许可证与隐私政策的最终适用范围、以及 Sophia 相对上游改动的版权说明，仍在核实与完善中（**待核实**）；如有出入，以上游仓库的原始文件为准。

---

*本项目为开源输入法，处于持续开发与验证中。文档中的“待核实”项会在确认后更新。*
