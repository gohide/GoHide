<div align="center">

# gohide

**Hide app windows, taskbar buttons and system-tray icons with one hotkey — then restore them exactly as they were.**

A boss key / focus & privacy tool for Windows 10 & 11 (x64 / ARM64). Free for up to 3 apps; Pro is a one-time US$19.99, no subscription.

### 🌐 [gohide.net](https://gohide.net/?utm_source=readme) · ⬇️ [Download](https://gohide.net/en/download?utm_source=readme) · 🛍️ [Microsoft Store](https://apps.microsoft.com/detail/9P8TJW0XK995) · 📖 [Docs](https://gohide.net/en/docs?utm_source=readme) · 💲 [Pricing](https://gohide.net/en/pricing?utm_source=readme)

</div>

![gohide — pick apps to hide and press one hotkey](https://gohide.net/press/gohide-1-before-hotkey.png)

## What it does

Press one global hotkey and the windows, taskbar buttons and tray icons you chose disappear — nothing flashes on screen, nothing lingers in Alt-Tab, no icon left behind. Press it again and everything comes back exactly where it was: same position, same size, same stacking order. Built for focus, screen-sharing, presentations and privacy.

Most "window hiders" leave a tray icon or a taskbar button behind. gohide removes every trace you choose — and restores it cleanly — even on the current Windows 11 notification area, where older tools quietly stopped working. [How tray hiding works on Windows 11 →](https://gohide.net/en/docs/tray-hiding-win11?utm_source=readme)

![After Ctrl+Alt+H — windows, taskbar buttons and tray icons gone](https://gohide.net/press/gohide-2-after-hotkey.png)

## Keep notes visible during a recording or screen share

**Ghost Mode in gohide Pro** keeps selected app windows visible and usable on your desktop while excluding their contents from supported recordings, streams and screen shares.

In **Settings → Ghost Mode**, add your notes app, enable protection and make a short test recording or check what a participant sees. In our Windows 11 test with OBS Windows Graphics Capture, we kept editing Notepad while the saved recording showed Calculator and File Explorer. Notepad appeared in the recording again after we turned protection off. [See the OBS test and setup steps](https://gohide.net/en/docs/hide-windows-while-streaming?utm_source=readme).

Ghost Mode can also hide the running taskbar button and tray icon while the app stays open. [See the Everything test](https://gohide.net/en/guides/everything-taskbar-tray-test?utm_source=readme).

## Features

- **Hide windows & taskbar buttons** — remove an app's windows and its taskbar button in one move; nothing lingers in Alt-Tab.
- **Hide system-tray icons** — the part most tools get wrong. Works on current Windows 11 builds.
- **Global hotkeys** — one hotkey hides everything at once, one restores everything; per-app hide/show hotkeys and a lock-screen hotkey too.
- **Restore in place** — everything returns exactly where it was; nothing gets stranded.
- **Mute or suspend while hidden** — silence a hidden app, or pause its process so a background game stops using CPU/GPU (suspend is Pro).
- **Ghost Mode** (Pro) — keep selected windows usable while excluding their contents from supported captures.
- **Privacy cover screen** (Pro) — the moment you hide everything, a cover image or a cover-story app drops over the desktop.
- **Hot corners & mouse triggers** (Pro) — hide all by flicking the mouse into a corner or pressing a side button.
- **Dynamic rules** (Pro) — auto-hide apps by window title or class instead of picking each one.
- **PIN lock** (Pro) — nobody at your desk can change your rules or reveal hidden apps.
- **Auto-hide when you step away** (Pro) — everything hides after 1–15 minutes idle.
- **Hide chosen apps at Windows startup** (Pro) — tray icons included.
- **Start with Windows, elevated** — via a Task Scheduler task, no UAC prompt on every boot.
- **Six languages** — English, 简体中文, Deutsch, Français, 日本語, 한국어; follows your Windows language or keeps the one you pick.
- **Light and private** — no account, no telemetry, works fully offline.

## Download

- **Website:** [gohide.net/en/download](https://gohide.net/en/download?utm_source=readme) — installer or portable zip.
- **Microsoft Store:** [apps.microsoft.com/detail/9P8TJW0XK995](https://apps.microsoft.com/detail/9P8TJW0XK995) — Microsoft-signed, auto-updates.
- **winget:** `winget install gohide.gohide`
- **This repo:** [Releases](https://github.com/gohide/GoHide/releases/latest) — the same installer the website serves.

The direct-download installer is not code-signed yet — if Windows shows a SmartScreen or publisher warning, see [why that happens and how to proceed safely](https://gohide.net/en/download/windows-warnings?utm_source=readme). The Store build is signed by Microsoft and has no such warning.

## Free vs Pro

| | Free | Pro (one-time purchase) |
|---|---|---|
| Hide windows, taskbar buttons & tray icons | ✅ up to 3 apps | ✅ unlimited |
| Global, per-app & lock-screen hotkeys, restore-all, mute on hide | ✅ | ✅ |
| Suspend hidden processes (save CPU/GPU) | — | ✅ |
| Ghost Mode for supported captures | — | ✅ |
| Privacy cover screen | — | ✅ |
| Hot corners & mouse triggers | — | ✅ |
| Dynamic auto-hide rules (by title/class) | — | ✅ |
| PIN lock for settings | — | ✅ |
| Remembered across restarts | your apps, global hotkeys & language | every setting |
| Price | free forever | US$19.99 one-time |
| Subscription or renewal fees | never | never |

No account, no trial nags — the free tier is free forever. Details: [gohide.net/en/pricing](https://gohide.net/en/pricing?utm_source=readme)

## Compared with other boss keys

Honest side-by-side pages: [Boss Key (MindGems)](https://gohide.net/en/alternatives/boss-key?utm_source=readme) · [Magic Boss Key](https://gohide.net/en/alternatives/magic-boss-key?utm_source=readme) · [HiddeX](https://gohide.net/en/alternatives/hiddex?utm_source=readme) · [Taskbar Hide](https://gohide.net/en/alternatives/taskbar-hide?utm_source=readme)

## When another tool fits better

- You want **every** window, desktop icon and the wallpaper gone at once → a whole-desktop boss key such as Boss Key (MindGems).
- You only want a tidier notification area long-term → Windows' own **Settings → Personalization → Taskbar → Other system tray icons** is enough.
- You need to hide from **monitoring software** that an app is running → gohide can't do that.
- You're not on Windows → gohide is Windows-only.

## Screenshots & press kit

![gohide settings](https://gohide.net/press/gohide-4-settings.png)

Logo, screenshots, a 16-second demo video and copy-ready boilerplate: [gohide.net/press](https://gohide.net/en/press?utm_source=readme)

## Support

- Docs & guides: [gohide.net/en/docs](https://gohide.net/en/docs?utm_source=readme)
- Email: support@gohide.net
- 简体中文官网：[getgohide.com](https://getgohide.com/?utm_source=readme)
