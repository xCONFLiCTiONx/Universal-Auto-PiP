# Universal Auto PiP

**Universal Auto PiP is a Chrome extension that toggles native Picture-in-Picture on any web video — even on sites that try to block it — and automatically hands off playback when a player swaps streams or advances to the next video.**

Many streaming sites disable Picture-in-Picture or swap `<video>` elements between ads, episodes, and playlist items, leaving your floating PiP window frozen or dead. Universal Auto PiP removes those restrictions, opens native Chrome PiP with a single click or shortcut, and keeps your floating window alive automatically.

---

## Why Universal Auto PiP?

- **Websites actively block Picture-in-Picture** — sites set `disablePictureInPicture` attributes to stop you from popping out videos while multitasking.
- **Nested frames and Shadow DOM hide players** — standard PiP bookmarklets and simple extensions miss videos embedded inside iframes or web components.
- **PiP windows freeze when streams change** — when an ad finishes, a playlist advances, or a site replaces its `<video>` element, native PiP stalls or closes.
- **Universal Auto PiP keeps video floating effortlessly** — it unblocks restricted players, picks the best active video in your tab, and hands off PiP automatically without another click.

---

## Key Features

- **One-Click & Shortcut Native PiP** — Click the toolbar icon, right-click **Toggle Picture-in-Picture**, or press `Alt+Shift+P` to pop out the active tab's video; press `Alt+Shift+O` to close PiP from anywhere.
- **Automatic PiP Unblocking** — Continuously removes `disablePictureInPicture` attributes and properties across the page, nested iframes, and open Shadow DOM trees.
- **Smart Video Selection** — Scans every accessible frame and Shadow DOM to pick the best ready video, prioritizing actively playing, audible, and largest visible players.
- **Live Health Watchdog & Seamless Handoff** — Monitors playback time and decoded video frames while PiP is open; if the current video ends, detaches, errors, or freezes, it seamlessly transfers PiP to the replacement video without closing the window.
- **Cross-Frame PiP Takeover** — Coordinates across frames in the same tab so PiP can automatically hand off even when the new video loads in a different iframe.
- **Pause-Safe Intelligence** — Respects user-paused videos and ignores tiny muted hover previews so your PiP window is never hijacked unexpectedly.

---

## How It Works

1. **Unblock Every Player** — As you browse, Universal Auto PiP watches the DOM and open Shadow DOM to clear `disablePictureInPicture` restrictions automatically.
2. **Toggle PiP Instantly** — Click the toolbar icon, use the right-click context menu, or press `Alt+Shift+P` to open native Chrome Picture-in-Picture on the best video in the current tab.
3. **Monitor Playback Health** — Once PiP opens, a lightweight watchdog tracks playback progress and decoded frames in real time.
4. **Seamless Auto-Handoff** — If the video ends, detaches, or stalls while another real video starts playing in the tab (even in another iframe), Universal Auto PiP transfers the PiP window automatically.

---

## Privacy & Security

- **100% Local Execution** — Video detection, unblocking, and health monitoring run entirely inside your browser.
- **Zero Telemetry or Tracking** — No browsing history, visited URLs, playback metadata, or media streams are ever collected or transmitted.
- **No Remote Code** — Pure Manifest V3 extension using standard Chrome `scripting`, `tabs`, and `contextMenus` APIs.
- **Open Source** — Licensed under GPL-3.0 for full transparency.

---

## How It Compares

| Capability | Chrome Native / Basic PiP Extensions | Universal Auto PiP |
|---|---|---|
| **Blocked Players (`disablePictureInPicture`)** | Respects site blocks and refuses to open | Automatically strips restrictions across DOM & Shadow DOM |
| **Iframes & Web Components** | Often misses embedded or Shadow DOM videos | Scans all accessible frames and open Shadow DOM |
| **Stream Swaps / Next Episode** | PiP freezes or closes when the video element swaps | Live watchdog performs gesture-free auto-handoff (even cross-frame) |
| **Hover Previews & Paused Videos** | Can hijack or fail unpredictably | Ignores tiny muted previews and respects user-paused playback |

---

## Installation

1. Clone or download this repository.
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Click **Load unpacked** and select the root folder of this project.
5. Pin **Universal Auto PiP** to your toolbar for one-click access.

## Usage

- **Toolbar Icon**: Click to toggle Picture-in-Picture for the active tab.
- **Context Menu**: Right-click anywhere on a page and select **Toggle Picture-in-Picture**.
- **Keyboard Shortcuts** (customizable at `chrome://extensions/shortcuts`):
  - `Alt+Shift+P` — Toggle Picture-in-Picture in the active tab.
  - `Alt+Shift+O` — Close any active Picture-in-Picture window across all tabs.

## Build

Package a release zip with:

```powershell
.\.build.ps1
```

## License

Licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) for details.
