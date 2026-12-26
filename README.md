<p align="center">
  <img src="./assets/banner.png" width="100%" alt="Tungarix. Arda, engineer in progress. Build things. Learn from them. Make the next one better. The Tungarix wolf mascot in a red jacket, sitting on a rooftop at night with a guitar.">
</p>

<p align="center">
  <a href="https://github.com/Aktenak/kagan"><b>Kağan</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/Aktenak/pati"><b>Pati</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/Aktenak/takvim"><b>Takvim</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/Aktenak/habit-tracker"><b>Habit Tracker</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/Aktenak/dosya-dolabi"><b>Dosya Dolabı</b></a> &nbsp; / &nbsp;
  <a href="https://aktenak.tech/en/"><b>Aktenak</b></a> &nbsp; / &nbsp;
  <a href="https://x.com/tungarix"><b>X</b></a> &nbsp; / &nbsp;
  <a href="https://github.com/Aktenak/takvim/issues"><b>Feedback</b></a>
</p>

<br>

I'm **Arda**, a.k.a. **Tungarix**. I'm an Electrical & Electronics Engineering student and co-founder of **[Aktenak](https://aktenak.tech/en/)**, a two-person software studio, where I look after everything from code to product.

This is where my tools live in the open: download them, read the code, and tell me when something breaks.

## Start here

<table>
  <tr>
    <td width="25%" valign="top">
      <sub>01 / CALENDAR</sub>
      <h3><a href="https://github.com/Aktenak/takvim">Takvim</a></h3>
      <p>A local-first desktop calendar. No account, no internet needed: your data stays on your machine.</p>
      <p><a href="https://github.com/Aktenak/takvim/releases/latest"><b>Download for Windows →</b></a></p>
    </td>
    <td width="25%" valign="top">
      <sub>02 / HABITS</sub>
      <h3><a href="https://github.com/Aktenak/habit-tracker">Habit Tracker</a></h3>
      <p>A local-first habit tracker. Habits, mood, tasks and focus sessions in one panel.</p>
      <p><a href="https://github.com/Aktenak/habit-tracker/releases/latest"><b>Download for Windows →</b></a></p>
    </td>
    <td width="25%" valign="top">
      <sub>03 / COMPANION</sub>
      <h3><a href="https://github.com/Aktenak/pati">Pati</a></h3>
      <p>A desktop companion that lives on your screen, talks with a local AI and remembers you. No ads, no tracking.</p>
      <p><a href="https://github.com/Aktenak/pati/releases/latest"><b>Download for Windows →</b></a></p>
    </td>
    <td width="25%" valign="top">
      <sub>04 / STUDIO</sub>
      <h3><a href="https://aktenak.tech/en/">Aktenak</a></h3>
      <p>A two-person studio based in Kocaeli, Türkiye. Small output, high care: narrow focus over broad promises.</p>
      <p><a href="https://aktenak.tech/en/studio/"><b>Meet the studio →</b></a></p>
    </td>
  </tr>
</table>

## New: Kağan

**A Turkish AI assistant that runs on your own computer.** It downloads Aktenak's own 4B model, Yıldırım, from inside the app (or uses your own GGUF file or a local server), searches your notes when you ask and checks with you before deleting a file. No account; chats stay on your PC. Windows, Turkish interface. Trial release (v0.3.1), so far tested on a single PC with an NVIDIA card. Free to use, including at work, but not to build a competing product ([PolyForm Shield](https://github.com/Aktenak/kagan/blob/main/LICENSE.md)); the source code is on GitHub. The Yıldırım model is licensed separately (CC BY-NC 4.0, no commercial use).

<p align="center">
  <a href="https://github.com/Aktenak/kagan">
    <img src="https://raw.githubusercontent.com/Aktenak/kagan/main/gorsel/ekran.png" width="100%" alt="Kağan's window: chat list on the left, the chat in the middle, and an approval card for deleting a file on the right.">
  </a>
</p>

**[Download for Windows →](https://github.com/Aktenak/kagan/releases/latest)** · [Project page](https://aktenak.tech/en/projects/kagan/) · [Model benchmarks](https://aktenak.tech/en/yildirim-benchmark/)

## Also new: Pati

**A desktop companion that lives on your screen.** It talks with a local AI (llama.cpp, Ollama or LM Studio), remembers you in plain Markdown notes, opens apps, handles small file tasks and reminds you to take breaks. No ads, no tracking; the AI runs on your own computer. Windows, Electron, MIT. Latest: v0.5.9.

**[Download for Windows →](https://github.com/Aktenak/pati/releases/latest)** · [Project page](https://aktenak.tech/en/projects/pati/) · [Fan packs](https://github.com/Aktenak/pati-fan-packs)

## On the workbench: Takvim

**No account, no internet needed, one file.** A desktop calendar for Windows with day, week and month views, recurring events, tasks you can drop onto the calendar, reminders, and `.ics` import and export. Built with Python + pywebview; your data lives in a local SQLite file. Interface in Turkish or English, light or dark.

**New in 1.11.0: public holidays and a fresh look.** Türkiye's national and religious holidays show as a strip in month, week and day views (display only, never written to your calendar, `.ics` or sync; can be turned off in Settings). Month cells are now rounded cards and forms are grouped. Optional automatic updates (since 1.10.0) stay off until you say yes, always ask before installing and check the download against the published SHA-256.

<p align="center">
  <a href="https://github.com/Aktenak/takvim">
    <img src="https://raw.githubusercontent.com/Aktenak/takvim/master/docs/screenshot.png" width="100%" alt="Takvim's week view: a mini month calendar and calendar list on the left, color-coded event blocks on the right.">
  </a>
</p>

**It's looking for its first real users.** Try it and tell me what's missing or broken: [open an issue](https://github.com/Aktenak/takvim/issues), or read more on the [product page](https://aktenak.tech/en/projects/takvim/).

**Now also on Android.** [Takvim (Android)](https://github.com/Aktenak/takvim-mobil) is the phone version: offline and account-free. Its network use is an optional Wi-Fi pairing with the desktop app and, since 0.4.0, an optional update check (off until you choose it; downloads are Wi-Fi-only by default and Android's own signature check has the last word). Pairing works like this: scan a QR code shown on the desktop with your phone's camera and the two devices sync directly over the same Wi-Fi, encrypted and pinned to the QR's certificate fingerprint, with a confirmation on both sides (no server, no cloud). Syncing by moving a file still works too. Sideload-only APK, early access (0.x). [Download the APK](https://github.com/Aktenak/takvim-mobil/releases/latest).

| Topic | In short |
| :--- | :--- |
| **Data** | On your machine, in local SQLite, with a daily automatic backup and recovery if the file gets damaged. No account, no server. |
| **Portability** | `.ics` import and export, so you can move in from or out to other calendars. |
| **Quality** | 1,176 tests, CI on every push; every release is security-reviewed, smoke-tested as a built `.exe` and ships with build attestation (GitHub Actions). |
| **License** | MIT |

<br>

## Also shipped: Habit Tracker

**No account, no server.** A desktop habit tracker: daily check-ins, a 30-day heat strip per habit, a Pomodoro focus timer, weekly tasks, mood tracking, a classic monthly grid view, and streak/completion stats — including a mood-to-completion correlation. Runs from the system tray, has keyboard shortcuts (`Ctrl+1..4` tabs, `Ctrl+N` new habit), an optional start-at-login toggle, an evening reminder if you haven't checked in yet, and a daily automatic local backup. Built with Flutter; your data lives in a local SQLite database.

<p align="center">
  <a href="https://github.com/Aktenak/habit-tracker">
    <img src="https://raw.githubusercontent.com/Aktenak/habit-tracker/master/docs/screenshot.png" width="100%" alt="Habit Tracker's daily panel: today's habits and mood picker on the left, 30-day heat strips in the middle, a focus timer and weekly tasks on the right.">
  </a>
</p>

Try it and tell me what's missing or broken: [open an issue](https://github.com/Aktenak/habit-tracker/issues), or read more on the [product page](https://aktenak.tech/en/projects/habit-tracker/).

**Now also on Android.** [Habit Tracker (Android)](https://github.com/Aktenak/habit-tracker-mobil) shares the desktop app's core: no account, no cloud, and it syncs with the desktop by file or over Wi-Fi with a QR code. Sideload-only APK, early access (0.x). [Download the APK](https://github.com/Aktenak/habit-tracker-mobil/releases/latest).

| Topic | In short |
| :--- | :--- |
| **Data** | On your machine, local SQLite. No account, no server. |
| **Backup** | Full JSON export/import — merge or replace. |
| **Platform** | Windows, portable — unzip and run. |
| **Quality** | 151 tests, CI on every push; every release is security-reviewed and ships with build attestation (GitHub Actions). |
| **License** | MIT |

<br>

## Also shipped: Dosya Dolabı

**Your files, sorted into real folders.** An Android app, designed for tablets and responsive on phones, that sorts PDFs, slides and documents into categories that are actual folders on the device. New downloads land in an inbox, categories nest, every file has a preview so you can recognize it even when its name says nothing, and there is undo plus a 30-day trash. Turkish interface, sideload-only APK, built with Flutter.

<p align="center">
  <a href="https://github.com/Aktenak/dosya-dolabi">
    <img src="https://raw.githubusercontent.com/Aktenak/dosya-dolabi/main/docs/screenshot.jpg" width="100%" alt="Dosya Dolabı's inbox with sample files: a category tree on the left, file cards with previews of a spreadsheet, a document, slides and PDFs on the right.">
  </a>
</p>

**Early access.** Checked in an Android 15 tablet emulator and on a real device with no problems so far; more testers on other devices are the point: [open an issue](https://github.com/Aktenak/dosya-dolabi/issues) or [download the APK](https://github.com/Aktenak/dosya-dolabi/releases/latest).

| Topic | In short |
| :--- | :--- |
| **Data** | Stays on your device. The app has no internet permission. |
| **Install** | APK from Releases; asks for Android's "all files access" so it can move files into folders. |
| **Quality** | 84 automated tests. |
| **License** | MIT |

<br>

## Contributions

Found and fixed two Windows installer/test bugs in [avenoxbeyin](https://github.com/avenoxai/avenoxbeyin) that broke the V2→V3 upgrade and hid 23 test failures on Python 3.14 — both merged same-day.
[#119](https://github.com/avenoxai/avenoxbeyin/pull/119) · [#126](https://github.com/avenoxai/avenoxbeyin/pull/126)

Traced two blockers that left a failed `update` unrecoverable, each reported with a full trace. The first, a Windows/MSIX deadlock, the maintainer fixed upstream in v3.6.0 and credited the report. For the second, where `recover` died on a stale checksum after a note was edited, I wrote the fix and its regression tests — merged the same day.
[#139](https://github.com/avenoxai/avenoxbeyin/issues/139) · [#162](https://github.com/avenoxai/avenoxbeyin/pull/162) · [#181](https://github.com/avenoxai/avenoxbeyin/issues/181) · [#182](https://github.com/avenoxai/avenoxbeyin/pull/182)

Reported an uninstall bug and a search-ranking gap measured on a real vault, then tested the contributed fixes against it on Windows. The tests caught that one fix would delete the user's own hook settings on uninstall, and that the new name boost also lifted generic-named archive notes; both were addressed before the fixes merged upstream.
[#353](https://github.com/avenoxai/avenoxbeyin/issues/353) · [#354](https://github.com/avenoxai/avenoxbeyin/issues/354) · [#355](https://github.com/avenoxai/avenoxbeyin/pull/355) · [#357](https://github.com/avenoxai/avenoxbeyin/pull/357)

<br>

---

<p align="center">
  <b>BUILD · LEARN · CREATE</b><br>
  <sub>Into systems design, AI, electronics, game development and music.</sub>
</p>
