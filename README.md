# JavaYIC

**独立开发者 · Windows 桌面工具**

我做语音输入、剪贴板和桌面提醒工具。希望常用操作随手可做，重要信息抬眼可见。

![层叠的桌面界面线稿](assets/cover-light.svg#gh-light-mode-only)
![层叠的桌面界面线稿](assets/cover-dark.svg#gh-dark-mode-only)

## 开发理念

先把最常用的动作做顺。入口放在手边，反馈跟着操作走。功能多起来之后，依然让日常用法保持简单。

## 精选项目

### AirNote · 悬浮桌面便签

把一行提醒、倒计时或番茄钟留在桌面上方。文字周围的透明区域可以直接点到下层窗口，提醒常在视线内，手头的工作也能继续。

![AirNote 的纯文字便签悬浮在写作窗口上，文字跨过窗口边缘，背景保持透明](assets/airnote.webp)

[项目文档](https://github.com/JavaYIC/airnote) · [下载 AirNote](https://github.com/JavaYIC/airnote/releases/latest)

### Sayso · Windows 语音输入

按右 `Alt` 开始口述，再按一次结束。Sayso 可以转写并润色，把结果填回当前光标。也支持划词翻译和基于当前上下文起草回复。语音功能需要配置模型服务。

![Sayso 流程示意：使用右 Alt 口述，处理后的文字填回光标](assets/sayso-flow.svg#gh-light-mode-only)
![Sayso 流程示意：使用右 Alt 口述，处理后的文字填回光标](assets/sayso-flow-dark.svg#gh-dark-mode-only)

[项目文档](https://github.com/JavaYIC/Sayso) · [下载 Sayso](https://github.com/JavaYIC/Sayso/releases/latest)

### CopiPop · Windows 剪贴板管理

用全局快捷键打开历史，按类型筛选文字、图片和链接，选中后粘贴回原来的窗口。经常复用的内容可以另存到带标签的素材库。

![CopiPop 流程示意：打开剪贴板历史、选择条目、粘贴回原窗口](assets/copipop-flow.svg#gh-light-mode-only)
![CopiPop 流程示意：打开剪贴板历史、选择条目、粘贴回原窗口](assets/copipop-flow-dark.svg#gh-dark-mode-only)

[项目文档](https://github.com/JavaYIC/CopiPop-Windows) · [全部公开项目](https://github.com/JavaYIC?tab=repositories)

## 技术栈

- **Windows 桌面** · `Python` / `Tk` · `C++17` / `Win32` · `C#` / `.NET` / `WPF`
- **界面与前端** · `WebView2` · `TypeScript` / `Electron` · `React` / `Vite`
- **本地存储** · `SQLite`

## 联系方式

欢迎通过 GitHub Issues 提交问题或分享你想简化的桌面操作。

[AirNote Issues](https://github.com/JavaYIC/airnote/issues) · [Sayso Issues](https://github.com/JavaYIC/Sayso/issues) · [CopiPop Issues](https://github.com/JavaYIC/CopiPop-Windows/issues)
