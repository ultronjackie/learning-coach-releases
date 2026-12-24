# Learning Coach

[中文](README.md)

A learning coach that runs on your own computer. Import your slides (PDF, PowerPoint, Word or images), and it explains them topic by topic, writes practice questions, answers what you ask, and remembers how far you got. Your course data stays on your computer.

This repository holds only the installers and the guide, for Windows and macOS.

## Download

Get the latest version from [Releases](https://github.com/ultronjackie/learning-coach-releases/releases/latest):

- **Windows: LearningCoach-version-setup.exe**. It installs into your own user folder, needs no administrator rights, and can be uninstalled under Settings → Apps.
- **macOS: LearningCoach-version-macos-universal.dmg**. For both Intel and Apple silicon, macOS 12 or later. Open it and drag Learning Coach into Applications.

## Opening it for the first time

- **Windows**: the app has no code signature, so you may see "Windows protected your PC". Click **More info → Run anyway**. A computer with Smart App Control turned on blocks unsigned apps completely, so you have to turn it off in Windows Security first.
- **macOS**: the app is not notarized by Apple, so it is blocked the first time. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
- Connect an AI under **Settings → AI Assistant**. You can use Claude Code, Codex, WorkBuddy or Qoder on your computer, or enter an API key. To look around first, choose the offline demo.
- Importing PowerPoint or Word files needs LibreOffice on your computer. On Windows, Microsoft Office works too. PDFs and images need neither.

## Upgrading from 0.61.2 or earlier

- Old slides, lessons, answers and practice do not move to the new version. Only course names and a few course settings do, so import your slides again.
- Your old data is not deleted. It is still in `%LOCALAPPDATA%\Learning Coach`. Please do not delete that folder.
- After installing, Learning Coach in the Start menu opens the new version. To see your old content, open `%LOCALAPPDATA%\Programs\Learning Coach\Learning Coach.exe` if you had it installed, or your old folder if you used the portable version.

## Data and updates

- Data is kept in `%LOCALAPPDATA%\com.fkkk.learning-coach` on Windows and `~/Library/Application Support/com.fkkk.learning-coach` on macOS.
- **Settings → About & Help → Check for updates** looks for a new version here. When there is one, download the installer and install it over the old version.

## Guide and feedback

- How each page works: [Guide](GUIDE.en.md)
- Problems and ideas: open an [issue](https://github.com/ultronjackie/learning-coach-releases/issues).

## License

[Proprietary software license (All Rights Reserved)](LICENSE). For personal, non-commercial use only. Changing, decompiling or redistributing it needs written permission.
