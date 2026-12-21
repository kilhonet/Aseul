# Aseul

**A free app for Windows and macOS that shows your Claude, Codex and other AI usage at a glance, right on the taskbar or menu bar.**

English · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md)

> This document is a translation. If anything differs, the [Korean version](README.ko.md) is authoritative.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011%20%7C%20macOS%2013%2B-0078D4)
![License](https://img.shields.io/badge/license-Freeware-brightgreen)
[![Download](https://img.shields.io/badge/download-kilho.net-orange)](https://down.kilho.net/aseul?lang=en)

![Aseul screen](images/aseul-en.png)

## Overview

Claude and Codex both have a 5-hour limit and a weekly limit, and other AI services have weekly or monthly limits of their own. You have probably hit one in the middle of work, or opened a usage page just to see how much you had left.

Aseul puts a **small circular gauge** on the taskbar, next to the clock (in the menu bar on macOS). One circle per account: the outer ring is weekly usage, the inner ring is 5-hour usage. Each ring fills clockwise from 12 o'clock as you use it, and goes from green to red as you get close to the limit. One glance tells you whether you are cutting it close.

Click the gauge to open the status window with exact usage, the time left until the next reset, when you will reach the limit at your current pace, and your usage over the last 7 days. Closing the window leaves the gauge on the taskbar, still updating.

## Features

- **Circular gauge** — a double ring per account (outer = weekly, inner = 5-hour). From left to right they start as Claude, Codex, Gemini, and you can change the order.
- **Five colour stages** — each ring is split into five 20 % segments: green, yellow-green, yellow, orange, red. Empty segments are shown faintly, so you always see which colour comes next.
- **Many AI services** — Claude · Codex · Gemini (Windows) · GitHub Copilot · Grok · Cursor · OpenCode Go · MiniMax Code. If you are signed in to the app you use, it appears by itself.
- **Sign in directly** — for Claude and Codex (ChatGPT), sign in through your browser from **Account** in Preferences. Usage shows up even without Claude Code or Codex installed, and if you are already signed in to them, Aseul simply reads that.
- **Multiple accounts** — add more Claude and Codex accounts and see them all together. Each account gets its own circle on the gauge and its own section in the status window.
- **Automatic refresh** — checks usage regularly to keep it up to date, and more often when you are closing in on a limit quickly.
- **Numbers on hover** — hover over the gauge to see one line per account, such as `Claude : 5% / 50%` (5-hour / weekly).
- **Clock-style status window** — the coloured arc is how much you have used, and the white hand is how much time has passed. If the colour is ahead of the hand, you are using it faster than the clock.
- **Limit estimate** — tells you when you will reach the limit at your current pace, such as **On track** or **Limit in about 48m at this pace**.
- **7-day history** — a chart that is always visible in the status window, with one bar per day showing weekly usage and how much was used that day.
- **Matches the taskbar theme** — on a light taskbar the gauge sits on a black LED panel; on a dark taskbar only the rings are shown. Switching themes takes effect immediately. You can also pick your own background colour or round the corners (Windows).
- **A gauge on every monitor** — the gauge also appears on the taskbar of a second monitor, and the status window opens on the monitor you click (Windows).
- **Only the services you use** — circles are drawn only for signed-in services. If you use only Codex, you see only the Codex circle. You can also hide an account you don't want to see, or drag services into a different order.
- **Nine themes** — System · Light · Dark · Lavender · Mint · Sepia · Pink · Midnight · Forest.
- **Run at startup** — turn it on or off in Preferences. The installer turns it on.
- **22 languages** — follows the system language, and you can switch right away in Preferences.

## Download / Installation

| Type | Link |
|---|---|
| Windows installer | [Download](https://down.kilho.net/aseul?lang=en) |
| Windows portable (ZIP) | [Download](https://down.kilho.net/aseul?lang=en&nosetup) |
| macOS (dmg) | [Download](https://down.kilho.net/aseul?lang=en&mac) |

The installer starts Aseul as soon as it finishes and turns on Run at startup. For the portable version, unzip it and run `Aseul.exe`. For macOS, open the dmg and drag Aseul to the Applications folder. The screens and menus in this document are based on the Windows version.

## Usage

### Getting started

1. Run Aseul. After a moment a **circular gauge** appears on the taskbar, just left of the notification area (in the menu bar on macOS).
2. If you are already signed in to a supported app such as **Claude Code**, **Codex** or **Antigravity** (Gemini), your usage shows right away. If not, the status window opens: click the settings button in its title bar to open Preferences, go to **Account** → **Add**, choose **Sign in to Claude** or **Sign in to Codex**, and finish in your browser.
3. Look at the gauge. The outer ring is weekly usage, the inner ring is 5-hour usage. The fuller the ring and the closer to red, the less you have left.
4. For exact numbers, **hover** over the gauge, or **click** it to open the status window.
5. Close the status window with its close button or **Esc**. The gauge stays and keeps updating.

### Screen layout

**Taskbar gauge**

| Element | Meaning |
|---|---|
| Circles (left to right) | One per account (signed-in services only; change the order in the status window). One empty circle when there is nothing to show |
| Outer ring | Weekly usage (monthly for services with a monthly limit, such as Copilot) |
| Inner ring | 5-hour usage (services with a 5-hour limit only) |
| Ring colour | 0–20 % green, 20–40 % yellow-green, 40–60 % yellow, 60–80 % orange, 80–100 % red |
| Hover | `5-hour % / weekly %` per account |
| Click | Open the status window |
| Right-click | Menu (table below) |

**Right-click menu**

| Menu | What it does |
|---|---|
| **Aseul** | Opens the status window — same as clicking the gauge |
| **Preferences** | Opens the Preferences window |
| **Made by Kilho Oh** | Opens the website |
| **Quit** | Quits Aseul |

**Status window**

| Element | Meaning |
|---|---|
| Settings button (title bar) | Opens Preferences |
| Service name | Icon and name, followed by the email of the signed-in account |
| **On track** · **Limit in about … at this pace** · **Limit reached** | Limit estimate based on your pace so far, for whichever of the 5-hour and weekly limits is more urgent |
| **5h** · **Weekly** dials | The number in the middle is your usage. The coloured arc is how much you have used; the white hand is the time passed since the reset. Services with a monthly limit show **Monthly** |
| **Resets in …** | Time left until that limit goes back to 0 |
| 7-day chart | One bar per day, with today on the far right |
| **⠿** | Appears on the left when you hover over a service. Drag it to change the order |

**Preferences**

| Tab | What you can do |
|---|---|
| **General** | Theme, language, gauge background and corners (Windows), run at startup |
| **Account** | Add, delete and sign in to accounts; show or hide them with the check boxes |
| **About** | Version, website, licences |

### Tips for common situations

**Checking what is left before a long task**
Hover over the gauge to see 5-hour / weekly usage right away, such as `Claude : 35% / 72%`. If weekly usage is close to the red segment, you can plan big jobs for after the reset.

**Finding out when a limit resets**
Click the gauge to open the status window. Below the 5h and Weekly dials you see the time left, such as **Resets in 2d 21h**.

**Checking whether you will last until the reset**
Look at the right end of the name line in the status window. **On track** means your current pace will carry you to the reset; something like **5h: Limit in about 48m at this pace** means you will reach the limit around then. You can also just check whether the colour on the dial has passed the hand.

**Seeing which days you used the most this week**
Each service in the status window has a last-7-days chart on the right. There is one bar per day, with today on the far right. Bar height is that day's weekly usage; the darker top part is how much it went up that day. Hover over a bar to see the date, weekly usage and that day's increase, such as `10/15(Thu) · 56% (+12%)`.

**Seeing Copilot, Grok or Cursor as well**
Nothing to do in Aseul. If you are signed in to the app on this PC, it appears by itself at the next check. The same goes for OpenCode Go and MiniMax Code; for GitHub Copilot, sign in to the GitHub CLI (`gh`). For services with a monthly limit, the outer ring and the second dial show monthly usage.

**Seeing Gemini usage as well (Windows)**
Just sign in to Antigravity with your Google account. At the next check a Gemini circle is added to the gauge and a Gemini section to the status window. If your account has no 5-hour limit, only the outer (weekly) ring is drawn, and the tooltip shows `-` in the 5-hour spot, such as `Gemini : - / 5%`.

**Using only the Claude app or website, or ChatGPT**
You don't need to install Claude Code or Codex. Right-click the gauge → **Preferences** → **Account** → **Add** and choose **Sign in to Claude** or **Sign in to Codex**; your browser opens. Once you have signed in, your usage appears.

**Using a work account and a personal account together**
In Preferences, go to **Account** → **Add** and sign in once more with another Claude or Codex account. Each account gets its own circle on the gauge and its own section in the status window. The tooltip adds the email, such as `Claude (kim@example.com) : 35% / 72%`, so you can tell them apart.

**Using just one service**
Nothing to set up. Only signed-in services get a circle on the gauge and a section in the status window.

**Hiding an account you don't want to see**
In **Account** in Preferences, clear the check box of that account. It goes away from the gauge, the tooltip and the status window. Your sign-in is kept, so checking it again brings it straight back.

**Putting the service you check most first**
Hover over a service in the status window, grab **⠿** on the left and drag it up or down. The circles on the gauge and the tooltip follow the same order, and it stays that way the next time you start Aseul.

**Checking which account the usage belongs to**
The email of the signed-in account is shown next to the service name in the status window. **Account** in Preferences lists the email and connection status of every account in one table.

**Using a light taskbar**
A black LED panel sits behind the gauge so the ring colours stay clear. Switch to dark and the panel goes away, leaving just the rings. Theme changes take effect immediately.

**Matching the gauge to your taskbar colour (Windows)**
Under **General** in Preferences, set **Gauge background** to **Choose color...** and pick the colour you want. Choose **None** to show only the rings. Turn on **Round gauge corners** to round the corners of the background.

**Changing the colours of the status window**
Pick one under **Theme** in **General** in Preferences. The status window and Preferences change right away.

**Using two monitors (Windows)**
If your second monitor has a taskbar, the gauge appears there too. Click the nearer gauge and the status window opens on that monitor.

**Changing the taskbar size**
When the taskbar height changes, for example with small taskbar buttons or a two-row taskbar, the gauge redraws to fit right away. The circles are tray-icon sized, so they stay sharp on high-DPI monitors.

**Showing the gauge every time the PC starts**
Turn on **Run at startup** under **General** in Preferences. The installer already turns it on.

**After signing in to Claude Code, Codex or Antigravity again**
Nothing to do in Aseul. The next check picks up the new values and the gauge carries on. Until then the status window shows the last values it received, dimmed.

**Running Aseul before signing in**
The status window opens with "No signed-in AI found. Add an account in Preferences.", and the gauge shows one empty circle. Sign in from **Account** in Preferences and you are ready to go. To do it later, close the status window and click the empty circle to open it again.

**Finding the status window again**
The status window does not add its own taskbar button. Clicking the gauge opens it in the middle of the monitor the gauge is on the first time, and where you last left it after that, or brings it to the front if it is already open. Running Aseul a second time also opens the status window instead of starting another copy.

**Using Aseul on macOS**
Click the gauge in the menu bar to open the status window right below it, and click outside to close it. Right-click for the same menu as on Windows.

**Quitting Aseul completely**
Right-click the gauge → **Quit**. Closing the status window alone does not quit; the gauge stays.

## Configuration

Right-click the gauge → **Preferences**, or click the settings button in the title bar of the status window. Changes apply right away.

| Item | Choices | Default |
|---|---|---|
| Theme | System, Light, Dark, Lavender, Mint, Sepia, Pink, Midnight, Forest | Dark |
| Language | System, 22 languages | System |
| Gauge background (Windows) | Automatic (matches the taskbar theme), None, Choose color | Automatic |
| Round gauge corners (Windows) | On, off | Off |
| Run at startup | On, off | On for the installer, off otherwise |
| Accounts | Add, delete, show or hide | All signed-in accounts |

Drag services in the status window to change their order. The gauge size matches your tray icons automatically.

## Requirements

- Windows 10 · Windows 11 (64-bit)
- macOS 13 or later (Apple Silicon · Intel)
- You need to be signed in to at least one supported AI service.
  - Claude: sign in with your Claude account in Aseul, or be signed in to Claude Code
  - Codex: sign in with your ChatGPT account in Aseul, or be signed in to Codex with a ChatGPT account (API key sign-in has no usage figures, so it is not shown)
  - Gemini (Windows): Antigravity installed and signed in with a Google account
  - GitHub Copilot: signed in to the GitHub CLI (`gh`)
  - Grok · Cursor · OpenCode Go · MiniMax Code: signed in to the app
- An internet connection is needed to fetch usage.
- No extra runtime is needed. The installer uses administrator rights only during installation.

## Updates

Aseul does **not** update itself. At launch it checks whether a new version exists and shows a notice; pressing **Yes** opens the download page and quits the program. New versions are released manually after internal verification and announced on the [Aseul page](https://kilho.net/aseul). See the [update policy notice](https://en.kilho.net/archives/notice/2940).

## License

Aseul is **freeware**. Use it anywhere — at the office, at home, in government offices, at school — free of charge and without restriction, and redistribute it freely.

## Links

- Website: <https://kilho.net/aseul>
- Forum: <https://kilho.top/forum/qna>
- X (Twitter): <https://www.twitter.com/kilhonet>

© KILHO.NET
