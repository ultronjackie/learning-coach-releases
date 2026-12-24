# Learning Coach guide

[中文](GUIDE.md)

Written for 1.1.0. This page explains how to use each part of the app. For installing, opening it the first time and upgrading from an older version, see the [README](README.en.md). In 1.1.0 parts of the English interface are still in Chinese. Later versions are fully in English.

## Getting started in three steps

1. **Connect an AI.** Click the gear in the top right and choose a way under **Settings → AI Assistant** (see [Connecting an AI](#connecting-an-ai)). To look around first, use the default offline demo. It shows built-in examples and does not really explain your slides.
2. **Create a course and import slides.** On the home page click **New Course**, enter a name, and choose **With a class** or **On my own**. **Materials** opens next. Click **Import files**, or drop files on the page.
3. **Start studying.** Go to **Study** and click the title of a section. The AI writes a lesson for it.

## Connecting an AI

- **Your own AI account**: enter an API key from OpenAI, Claude, Gemini or DeepSeek. Click **Save key**, and change the model if you like.
- **Local tools & sign-in**: sign in to ChatGPT, or use Claude Code, Codex CLI, WorkBuddy or Qoder on this computer. WorkBuddy and Qoder have **Install** and **Sign in** buttons here. Install and sign in to Claude Code and Codex yourself first.
- **Official cloud service**: needs a cloud address and an account. Without them, use one of the two above.

Then click **Test connection**. A green dot on the gear means the current AI has been tested, orange means it has not. The offline demo has no dot.

## Home page

- **Up Next**: the first course in your list. A course set to **Cram** with an exam within 7 days comes first. **Continue** opens it, and **5-Min Quick Start** also starts a 5-minute timer.
- **My Courses**: click a card to open the course, and use ↑ ↓ on the card to change the order. Archived courses are under **Archived courses** at the bottom and can be restored at any time.
- **Due for Review**: what you finished comes back after 1, 3, 7, 14 and 30 days. Click **Review** to go through it and **Mark Done** when you are finished. You can undo that.
- **Last 14 Days**: how often you studied each day, and your streak. One day off a week does not break it. Open the focus statistics to see your total time.
- **30s Warm-Up**: a quick question for when you don't feel like opening the slides yet.

## Study

Sections and lessons are on the left. On the right are the slides, with the chat below them. Drag the dividers to resize, and double-click one to reset it.

### Sections and lessons

- **Sections**: slides are split into sections by topic, each with its pages and a summary. Click a title to open its lesson. It is written the first time and opens straight away after that. Clicking the page numbers only moves the slides on the right.
- **Older lessons**: lessons written before are in the list above the sections.
- **Lost / Got it**: at every part of a lesson. **Lost** adds the part to your unclear points and brings its review forward.
- **Highlight / Ask with a quote**: select some text in a lesson, then click one of these at that paragraph.
- **Quick exercise**: write your answer and submit it for grading, or look at a hint or the **Reference answer** first. If you got it wrong, click **Add to notebook**.
- **Finishing a section**: mark it as finished at the end, and it comes back for review later. The button at the bottom leads to the next section. You can also leave yourself a note there, which shows under Up Next on the home page.

### Reading the slides

- The toolbar switches files, opens the contents, zooms, jumps to a page and goes full screen. `Ctrl + F` searches the current PDF. Scanned files have no text to search.
- Select text on a slide and click **Ask**.
- If a formula or a picture is hard to select, click the box button, or hold `Shift` and drag a box. The screenshot goes into the chat.
- **Unclear** saves the current page, so you can go through all of them later in **Review & Exams**.

### Chat

- Type a question under **Ask Anything**. `Enter` sends it and `Shift + Enter` starts a new line. The settings can change this to `Ctrl + Enter`.
- Paste a picture with `Ctrl + V`, or click the camera for a screenshot. The model has to be able to read images.
- **Explain This Page Simply**: the AI explains the current page in three points.
- If an answer is not clear, click **Follow up**. **Stop** ends an answer and keeps what is already written.

## Practice

1. Let the AI write questions: enter a topic if you like, choose how many, and generate them.
2. For multiple choice, click an option. For written questions, type, or paste or upload up to 4 pictures each.
3. Grade the question. If your answer has pictures, the text is recognised first. Compare it with the picture, correct it, then confirm and grade.

To write by hand, turn on **Handwriting pad in Practice** under **Settings → Appearance & Language**. Written questions then let you switch between typing and handwriting, and both drafts are kept.

Switch questions in the top right and sets in the top left. A deleted set cannot be restored.

## Review & Exams

The number on the tab counts mistakes and unclear points you have not mastered yet.

- **Recall for today**: try to remember first, then click **Remembered** or **Forgot**. The next review moves accordingly.
- **Exam cheat sheet**: made from what you have studied. Click **Update cheat sheet** to write it, then **Print A4** or **Export MD**.
- **Mock exams**: click **New mock exam**, and **Start timer** if you like. Your answers are saved as you type. When you are done click **Submit for grading**, then ask the AI for comments. Import past papers first to get questions closer to the real exam.
- **Learning path and placement**: check yourself with 3 questions, add your own chapter plan, or get changed versions of questions on a later day.
- **Highlights**: everything you highlighted. **Pin to cheat sheet** puts one at the top of the cheat sheet.
- **Mistakes and unclear points**: filter by mistakes, unclear points or page. Click **Mastered** once you know one.

## Materials

- **Import files**: PDF, PowerPoint, Word, Excel, images, Markdown and TXT, up to 250 MB each. Office files are turned into PDFs first, which needs LibreOffice, or Microsoft Office on Windows.
- **Link folder**: choose the folder where you keep your slides. New files are looked for when you open the course or return to the window, and are only added when you click **Import all**. **Unlink folder** stops this and leaves the files alone.
- **Type of file**: each file can be slides, exercises, notes or a past paper.
- **Exams**: enter a date, and the home page counts down to it.
- **Knowledge map**: click **Refresh map** to make one. Switch between **Tree** and **Graph**, and add or remove points and links yourself. Making it again replaces your changes, and the app asks first.
- **Course importance**: cram, light, balanced or in depth. It decides how detailed lessons are and what reviews focus on. Next to it you can note the page your teacher has reached.
- **Archive / Delete**: archive a course you are not studying now. Deleting removes everything in it and cannot be undone.

## Search and focus

- **Search**: click the search box or press `Ctrl + K` to search slides, lessons, highlights and mistakes in all courses. A result opens at the right place.
- **Mini Pomodoro**: click the timer in the top bar and pick 5, 15 or 25 minutes. It can belong to a course.
- **Focus statistics**: open them from the home page or the timer to see your time by year, month or week. You can also add time by hand.

## Settings

### Appearance & Language

- The interface language (Chinese or English), light and dark mode, color and text size.
- How long lessons are, which key sends a question, how fast answers come, and the default focus time. Faster answers only work with Claude Code.
- Switches for quick exercises, the handwriting pad, the study record and shortcuts.
- **Closing the window keeps the app in the tray**: off by default. When on, the close button only hides the window. To quit, use **Quit** in the menu of the tray icon.

### Sync & Local Data

This page appears once you turn on **Pro Mode** at the left of the settings.

- **Obsidian**: choose your vault, and **Sync to Obsidian** appears in the top right of a course. Notes go into the "Learning Coach/course name" folder of the vault. Syncing again only updates what Learning Coach wrote and never what you wrote outside its markers.
- **Notion**: enter the page link and the integration key, click **Check connection**, then **Sync now**. This syncs a summary of your progress.
- **Backup & restore**: **Export backup** saves your courses, lessons and slides, without keys. **In 1.1.0 restoring brings back only course names and lessons, as a separate course. Slides have to be imported again, and answers, mistakes, highlights, practice and review progress are not restored.** To keep everything, quit the app and copy the whole data folder.
- **All courses**: open, archive or restore courses.
- **Open folder**: opens the folder with your study data.

### About & Help

- **Check for updates**: tells you when there is a new version. Download the installer from the [release page](https://github.com/ultronjackie/learning-coach-releases/releases/latest) and install it over the old one.
- **Report a problem / Suggest a feature**: opens GitHub, where you need an account.
- **Help improve the teaching**: can be turned off at any time. 1.1.0 has no address to send to, so nothing is sent.

## Shortcuts

On a Mac, use `⌘` instead of `Ctrl`.

| Keys | What they do |
| --- | --- |
| `Ctrl + K` | Search all courses |
| `Ctrl + F` | Search the current PDF |
| `Ctrl + Z` | Undo the last action, such as marking as done, removing a file or archiving a course |
| `Alt + ←` / `Alt + →` (on a Mac also `⌘ + [` / `⌘ + ]`) | Back / forward |
| `Alt + Shift + P` | Open or close the mini Pomodoro |
| `?` | Open the guide |

All of them except `Ctrl + F` can be turned off together under **Settings → Appearance & Language**.

## Your data

- Courses, slides and study records are on your own computer: `%LOCALAPPDATA%\com.fkkk.learning-coach` on Windows and `~/Library/Application Support/com.fkkk.learning-coach` on macOS.
- When lessons, questions, answers or grades are written, the slides, questions and pictures they need are sent to the AI service you chose. The offline demo sends nothing.
- Installing a new version over the old one does not delete this data.
