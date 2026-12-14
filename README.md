# gohide for Windows

**Hide selected apps without closing them.** Choose Discord and Steam, then press `Ctrl+Alt+H`. Your editor stays on screen. Press `Ctrl+Alt+Shift+H` to bring them back.

gohide is a boss key for Windows 10 and 11. Hide windows, taskbar buttons and supported system tray icons together, or [keep your notes open during a screen share](#keep-notes-out-of-a-recording-or-screen-share).

**Free for up to 3 apps.** No time limit. No account required.

**[Download free](https://gohide.net/en/download?utm_source=readme)** · [Microsoft Store](https://apps.microsoft.com/detail/9P8TJW0XK995) · [Latest release](https://github.com/gohide/GoHide/releases/latest) · [Free vs Pro](#free-vs-pro) · [中文官网](https://getgohide.com/zh?utm_source=readme)

| Before hiding | After `Ctrl+Alt+H` |
| :---: | :---: |
| ![Edge, Notepad and Paint open on a Windows 11 desktop](https://gohide.net/screenshots/compare-proof-en-before.webp) | ![The same desktop with the selected windows hidden and the taskbar still available](https://gohide.net/screenshots/compare-proof-en-after.webp) |

## Try it with Notepad

1. Open one Notepad window beside another app. Type a few words.
2. In gohide, click the **Notepad** row and choose **Manage and hide** below the list. The other app stays visible. Checking **Manage** alone adds the app without hiding it.
3. Select **Show all** or press `Ctrl+Alt+Shift+H`. Your text is still there. Clear **Manage** to remove Notepad from your list.

| Default shortcut | Action |
| --- | --- |
| `Ctrl+Alt+H` | Hide all managed apps using each app’s settings |
| `Ctrl+Alt+Shift+H` | Show all manually hidden apps |
| `Ctrl+Alt+G` | Bring gohide back |
| `Ctrl+Alt+Shift+G` | Hide the gohide window |
| `F1` in gohide | Reopen Quick start |

To toggle one app with the same keys, right-click it and choose **Set shortcut…**. [Customize shortcuts](https://gohide.net/en/docs/hotkeys?utm_source=readme)

**Still missing a window?** Open **Hidden**. **Show all** leaves Pro auto-hide rules active. In **Settings → Auto-hide rules**, edit or remove every rule that matches the window. [Recovery guide](https://gohide.net/en/docs/troubleshooting?utm_source=readme#recover)

## Choose what happens when you hide an app

By default, new windows from hidden apps stay hidden too. Right-click an app and open **App options** to customize it.

- **Quiet a chat app.** Choose **Keep running with sound muted** to keep receiving messages silently.
- **Hide just a tray icon.** Leave the window visible and hide the icon beside the clock. [Tray support](https://gohide.net/en/docs/hide-tray-icons-windows-11?utm_source=readme) varies by app and Windows version. Pinned taskbar shortcuts can remain visible.
- **Group a game with its launcher.** Select both under **Linked programs** to hide and restore them together. Use **Keep running** for downloads. Pausing a process in Pro can interrupt downloads, calls or saves.

## Keep notes out of a recording or screen share

On a single monitor, you can read your script while viewers see the demo behind it. This requires Windows 11 or Windows 10 version 2004 or later and a supported capture method.

- **Free** — In **Settings → Ghost Mode**, choose **Open protected notes (free)**. Hiding the window keeps your draft for the session. Closing it clears the text.
- **Pro** — Add an app such as Notepad to **Ghost Mode**, turn it on and check the app’s status. You can also [hide its taskbar button and tray icon](https://gohide.net/en/guides/everything-taskbar-tray-test?utm_source=readme) while you type.

[Watch the 30-second OBS test](https://gohide.net/en/docs/hide-windows-while-streaming?utm_source=readme#demo). On Windows 11 with Windows Graphics Capture, we edited Notepad while the recording showed Calculator and File Explorer. Turning Ghost Mode off brought Notepad back into the recording.

**Before going live**, use **Presentation check**. Review a test recording or join from a second device. Confirm that viewers see the demo without notes or black gaps. Check notifications and audio separately. Repeat after switching sources.

In Pro, the **Ghost shortcuts** bar can alert you to window changes and switch OBS to a fallback scene. [Set up Ghost Mode and check compatibility](https://gohide.net/en/docs/ghost-mode?utm_source=readme)

## Free vs Pro

| Feature | Free | Pro |
| --- | --- | --- |
| Managed apps | Up to 3 | Unlimited |
| Hide windows, taskbar buttons and supported tray icons | Yes | Yes |
| Mute on hide, global shortcuts and Lock Windows | Yes | Yes |
| Per-app shortcuts | Until you exit gohide | Saved across restarts |
| Capture protection | Built-in notes window | Built-in notes, gohide and compatible apps |
| [Auto-hide rules](https://gohide.net/en/docs/dynamic-selection?utm_source=readme) by program, window title or class | — | Yes |
| Start at sign-in, hot corners, mouse buttons and idle triggers | — | Yes |
| Pause processes, show a privacy cover or require a PIN for Settings | — | Yes |

Free remembers managed apps, hide and mute choices, global shortcuts and language. [Pro](https://gohide.net/en/pricing?utm_source=readme) is a one-time purchase with updates included. Each website key covers one PC at a time. [Activate an existing license](https://gohide.net/en/docs/activation?utm_source=readme)

## Download

[Download for Windows 10 or 11](https://gohide.net/en/download?utm_source=readme). gohide runs natively on x64 and under x64 emulation on ARM64.

- **Microsoft Store** offers a Microsoft-signed package and automatic updates.
- **Installer** and **Portable** include the runtime. For portable builds, extract the entire ZIP and run `gohide.exe`.
- **Portable Lite** requires the .NET 10 Desktop Runtime for Windows x64.
- **WinGet** users can run `winget install --id gohide.gohide --exact`.

On [GitHub Releases](https://github.com/gohide/GoHide/releases), choose the Setup EXE or a portable ZIP under **Assets**. [Check a Windows warning or verify the installer](https://gohide.net/en/download/windows-warnings?utm_source=readme).

[Version 6.8.7](https://github.com/gohide/GoHide/releases/tag/v6.8.7) improves Windows 10 tray stability. On Windows 10 and 11, an icon hidden by several rules returns when the last matching rule releases it.

## Help and languages

Closing the main window keeps gohide running. To quit, right-click its tray icon and choose **Exit**.

gohide hides and restores apps locally. The desktop app sends no usage telemetry, window titles or hidden app names. Running processes remain visible in Task Manager. [Privacy and online services](https://gohide.net/en/legal/privacy?utm_source=readme)

[Getting started](https://gohide.net/en/docs/getting-started?utm_source=readme) · [Documentation](https://gohide.net/en/docs?utm_source=readme) · [Compare boss keys](https://gohide.net/en/docs/best-boss-key-apps?utm_source=readme) · [Screenshots and press kit](https://gohide.net/en/press?utm_source=readme) · [support@gohide.net](mailto:support@gohide.net)

**Seven interface languages** · [English](https://gohide.net/en?utm_source=readme) · [简体中文](https://getgohide.com/zh/download?utm_source=readme) · [Deutsch](https://gohide.net/de?utm_source=readme) · [Español](https://gohide.net/es?utm_source=readme) · [Français](https://gohide.net/fr?utm_source=readme) · [日本語](https://gohide.net/ja?utm_source=readme) · [한국어](https://gohide.net/ko?utm_source=readme)
