# PTL Muninn for Windows and Linux

One window for both systems, made with [Tauri](https://tauri.app). It drives the same
engine as the Mac app, through the same protocol (`docs/PROTOCOL.md`), with the same
sentences in the same seven languages. It holds no import logic.

The user guide, in PDF: [English](notice/User-Guide-PTL-Muninn-EN.pdf), [français](notice/Notice-PTL-Muninn-FR.pdf).
`notice/faire.sh` makes both.

| Windows | Linux |
| --- | --- |
| ![The window on Windows](pictures/windows.png) | ![The window on Linux](pictures/linux.png) |

| Folder | What it is |
| --- | --- |
| `ui/` | The page: `model.js` (what happens, as in `AppModel.swift`), `screens.js` (what is drawn), `words.js` (languages, sizes, days). No library, no build step. |
| `strings.json` | The few sentences that differ from the Mac app, in the seven languages. `tools/strings.py` writes `ui/strings.js` from it and from `app/Resources/Localizable.xcstrings`: run it after a change to either. |
| `src-tauri/` | The app: starts the engine, opens and chooses folders, takes the card out, keeps the computer awake during a copy, opens the report of a problem. |
| `tools/parts.py` | Puts the engine, a Python and ExifTool in the app. Pinned and checked. |
| `tools/dev.py` | The page in a browser, on a pretend computer whose drives are folders. |
| `tools/smoke.py` | A small import with the parts of an installed app. |
| `tools/open.sh` | Opens the installed window on Linux and checks that the engine starts and stops with it. |

What only a system can say is in `engine/muninn/platform/windows.py` and `linux.py`.

## Build

On the system the app is for, with Rust, Node and Python 3.12 or later:

    python desktop/tools/parts.py
    cd desktop && npx @tauri-apps/cli@2 build

`.github/workflows/desktop.yml` does it on both, tests the engine, installs the app and
opens it.

## Not there, compared with the Mac app

- The raven's animation.
- Opening by itself when a card goes in, and updates from inside the app.
- A signature: Windows shows a SmartScreen warning at the first start.
