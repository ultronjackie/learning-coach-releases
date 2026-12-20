# Learning Coach

在你自己电脑上运行的学习教练：导入课件（PDF、PPT、Word、图片），它按页数一段段帮你写讲解、出练习、答疑，并记下你学到哪里。数据都存在你的电脑上。

这个仓库只放 Windows 安装包和使用说明，程序里的「检查更新」「一键更新」也从这里下载。

## 下载

到 [Releases](https://github.com/ultronjackie/learning-coach-releases/releases/latest) 下载最新版：

- **LearningCoach-版本-setup.exe**：安装版。装在你自己的用户目录，不需要管理员权限，开始菜单里会有 Learning Coach，能在「设置 → 应用」里卸载。
- **LearningCoach-版本-portable.zip**：便携版。解压后双击 `Learning Coach.exe`，数据存在旁边的 `data` 文件夹里，适合放在 U 盘。

## 第一次打开

- 程序没有代码签名，Windows 可能显示「Windows 已保护你的电脑」，点 **更多信息 → 仍要运行**。开了「智能应用控制」的电脑会直接拦下未签名的程序，需要先在 Windows 安全中心里把它关掉。
- 点快捷方式后它在后台运行，并在浏览器里打开，没有别的窗口。要退出，到 **设置 → 数据保存** 点 **退出 Learning Coach**。
- 第一次使用时，设置会带你连接 AI：Claude Code、WorkBuddy、Qoder、Codex，或者填一个 API 密钥（DeepSeek 最便宜）。Notion 同步是可选的。
- 安装版的数据在 `%LOCALAPPDATA%\Learning Coach`，卸载时不会删除。

## 更新

**设置 → 检查更新** 会看这里有没有新版本。安装版点「更新到 vX」会自动下载、安装并重新打开，数据不受影响；便携版下载新的压缩包，把旧文件夹里的 `data` 文件夹拷过去。

## 使用说明和反馈

- 每个界面怎么用：[使用说明](GUIDE.md)
- 遇到问题或想要新功能：在 [Issues](https://github.com/ultronjackie/learning-coach-releases/issues) 里提，或在程序 **设置 → 反馈** 里点「报告问题」「建议新功能」。

## 许可证

[专有软件许可协议（All Rights Reserved）](LICENSE) — 仅限个人非商业使用，未经书面授权不得修改、反编译或再分发。
