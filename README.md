<p align="center">
  <img src="images/icon.png" width="128" alt="Mopen icon">
</p>

<h1 align="center">Mopen</h1>

<p align="center">Double-click a file and choose which app opens it.</p>

<p align="center"><a href="https://github.com/embedint-mopen/Mopen/releases/latest"><b>Download the latest version</b></a></p>

## What it does

Mopen sits in the menu bar. For the file types you register with it, a double-click no longer goes straight to one app: a small row of app icons appears at the pointer, and you pick the one you want to use to open the file this time.

Return opens the selected app, the arrow keys or Tab move, the number keys pick directly, and Esc or a click outside cancels. A file type with only one app in its list opens straight away, because one app is not a choice.

## Install

1. Download `Mopen-<version>.dmg` from the [latest release](https://github.com/embedint-mopen/Mopen/releases/latest).
2. Open it and drag Mopen into Applications.
3. Open Mopen from Applications. It lives in the menu bar, not in the Dock.

Mopen needs macOS 26 or later. It is signed with a Developer ID and notarised by Apple.

## Settings

Click the Mopen icon in the menu bar and choose Settings…

- **File Types:** Group extensions into rules (one "Web pages" rule can cover html, htm, and xhtml) and list the apps to offer for each, in order. Register hands those types to Mopen; macOS asks you to confirm each type once. Restore previous handlers gives every type back to the app that had it before.
- **Web Links:** Set the browser that clicked web links open in. When you register .html files with Mopen, macOS also treats Mopen as your web browser, so Mopen passes every clicked link straight on to the browser you choose here. HTML files still get the popup.
- **General:** Open at login, where the popup appears, and updates.

Installing Mopen changes no file associations by itself. Only Register does.

## Updates

Mopen checks for a new version once a day and asks before installing it. To check now, choose Check for Updates… in the menu, or click Check for Updates… in Settings › About. In Settings › General, Updates turns the daily check off, or lets updates install without asking.

---

© 2026 Embedint
