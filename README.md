# Learning Coach

在你自己电脑上运行的学习教练：导入课件（PDF、PPT、Word、图片），它按主题板块帮你写讲解、出练习、答疑，并记下你学到哪里。课程数据存在你的电脑上。

这个仓库只放安装包和使用说明，支持 Windows 和 macOS。

## 下载

到 [Releases](https://github.com/ultronjackie/learning-coach-releases/releases/latest) 下载最新版：

- **Windows：LearningCoach-版本-setup.exe**。装在你自己的用户目录，不需要管理员权限，能在「设置 → 应用」里卸载。
- **macOS：LearningCoach-版本-macos-universal.dmg**。Intel 和 Apple 芯片通用，需要 macOS 12 或更高版本。打开后把 Learning Coach 拖进「应用程序」。

## 第一次打开

- **Windows**：程序没有代码签名，可能显示「Windows 已保护你的电脑」，点 **更多信息 → 仍要运行**。开了「智能应用控制」的电脑会直接拦下未签名的程序，需要先在 Windows 安全中心里把它关掉。
- **macOS**：程序没有经过 Apple 公证，第一次会被拦下。到 **系统设置 → 隐私与安全性**，点 **仍要打开**。
- 到 **设置 → AI 助手** 连接 AI：可以用本机的 Claude Code、Codex、WorkBuddy、Qoder，也可以填 API 密钥。想先看看效果，可以选离线体验模式。
- 导入 PPT 或 Word 需要电脑上装有 LibreOffice，Windows 上有 Microsoft Office 也可以。PDF 和图片不需要。

## 从 0.61.2 或更早版本升级

- 旧课件、讲解、答疑和练习记录不会带到新版，只会带过来课程名和少量课程设置。需要在新版里重新导入课件。
- 旧数据不会被删除，还在 `%LOCALAPPDATA%\Learning Coach`，请不要删除这个文件夹。
- 安装后，开始菜单里的 Learning Coach 会指向新版。想看旧版内容，安装版可以打开 `%LOCALAPPDATA%\Programs\Learning Coach\Learning Coach.exe`，便携版照常打开原来的文件夹。

## 数据和更新

- 数据保存在 Windows 的 `%LOCALAPPDATA%\com.fkkk.learning-coach`，或 macOS 的 `~/Library/Application Support/com.fkkk.learning-coach`。
- **设置 → 关于与帮助 → 检查更新** 会看这里有没有新版本。有新版时，下载安装包覆盖安装即可。

## 使用说明和反馈

- 每个界面怎么用：[使用说明](GUIDE.md)。其中部分内容仍按 0.61.2 编写，和新版界面可能不同。
- 遇到问题或想要新功能：在 [Issues](https://github.com/ultronjackie/learning-coach-releases/issues) 里提。

## 许可证

[专有软件许可协议（All Rights Reserved）](LICENSE) — 仅限个人非商业使用，未经书面授权不得修改、反编译或再分发。
