# DialWheel

**Turn your earbuds into a remote control for Windows.**

DialWheel takes the buttons and the volume dial on wireless earbuds (built and tested with
**CMF Buds Pro 2**) and turns them into a radial menu on your screen. Press the earbud to open the
wheel, turn the dial to pick a mode, press again to select — then the dial scrolls pages, changes
brightness, switches tabs, zooms, and more. No extra hardware, no drivers.

```
press bud  →  wheel opens  →  turn dial to pick  →  press to select  →  turn dial to control
```

---

## Download

**[⬇ Download DialWheel.exe (v1.7)](https://github.com/s-k-0-1/dialwheel/releases/latest/download/DialWheel.exe)**
· optional: [DialWheel-settings.ini](https://github.com/s-k-0-1/dialwheel/raw/main/download/DialWheel-settings.ini)

1. Click the link above to download **`DialWheel.exe`**.
2. Put it in any folder, e.g. `Documents\DialWheel\`. To change settings, put
   `DialWheel-settings.ini` in the same folder.
3. Double-click it. A wheel icon appears in the system tray (bottom-right, near the clock).

SHA-256 of `DialWheel.exe` v1.7:
`cb556a553e71a187ddf5c34186a1ebf774d92df9f61542c24097056170a75479`

Requirements: **Windows 10 or 11** and **.NET Framework 4.x** (already installed on every
Windows 10/11 PC). No installer, no admin rights.

> Windows SmartScreen may warn "Windows protected your PC" because the app isn't code-signed.
> Click **More info → Run anyway**.

To start it with Windows: press `Win + R`, type `shell:startup`, and put a shortcut to
`DialWheel.exe` in that folder.

---

## How to use

| Earbud action | What it does |
|---|---|
| **Single press** (Play/Pause) | Opens the wheel · selects the highlighted item |
| **Turn the dial** | Moves around the wheel · controls the selected mode |
| **Double / triple press** (Next / Previous track) | Back: from a mode to the wheel, or closes the wheel |

The wheel closes on its own after 6 seconds of no input.

### Wheel modes

| Mode | Dial turns… |
|---|---|
| **Apps** | through an app drawer, press to launch |
| **Scroll** | the page up and down |
| **Volume** | the system volume |
| **Brightness** | screen brightness, 5% per click |
| **Media** | previous / next track |
| **Tabs** | browser tabs left / right |
| **Arrows** | arrow keys (slides, lists) |
| **Zoom** | zoom in / out |
| **TaskView** · **Window** · **Desktop(s)** | through open windows and virtual desktops |
| **Mic** · **Screenshot** · **Lock** · **Undo** | one-press actions |

### Test without earbuds

| Keys | Same as |
|---|---|
| `Ctrl + Alt + Space` | press |
| `Ctrl + Alt + ← / →` | turn the dial |
| `Ctrl + Alt + Backspace` | back |

---

## Settings

Everything is in **`DialWheel-settings.ini`**, next to the exe. Edit it, save, then right-click
the tray icon → **Reload settings**.

| Setting | Default | What it does |
|---|---|---|
| `OpenKey` | `PlayPause` | Which button opens the wheel and selects |
| `BackKeys` | `NextTrack, PrevTrack` | Buttons that go back |
| `UseVolumeAsDial` | `true` | Read the dial's volume changes as wheel turns (and put your volume back) |
| `InvertDial` | `false` | Swap dial direction |
| `DialDebounceMs` | `35` | Ignore ticks faster than this — raise it if one click moves two steps |
| `AutoCloseSeconds` | `6` | Close the wheel after this long with no input |
| `ScrollAmount` | `120` | Scroll per dial click (120 = one mouse-wheel notch) |
| `BrightnessStep` | `5` | Brightness change per click, in % |
| `WheelSize` | `300` | Wheel size in pixels |
| `Position` | `TopCenter` | `TopCenter`, `Center` or `BottomCenter` |
| `TestHotkeys` | `true` | Enable the keyboard shortcuts above |
| `Items` | 13 modes | Which modes appear on the wheel, in order |
| `PinnedApps` | Explorer, Calculator, Settings | `Name \| program-or-link` entries at the end of the app drawer |

---

## How it works

Earbuds don't expose their dial to apps directly — on Windows the dial just changes the volume, and
the buttons send play/pause and track keys. DialWheel listens to all of these and reinterprets them:

1. **Buttons** — it listens to raw HID input (consumer-control page `0x0C`, telephony page `0x0B`,
   system controls `0x01/0x80`) **and** to the Windows media session, so a press is caught whichever
   way the earbuds report it.
2. **Dial** — when the wheel is open, each volume change is turned into a *Next* or *Prev* step,
   and the volume is immediately put back where it was, so your sound doesn't change.
3. **State machine** — `Idle → Menu → Mode`. Signals (`Select`, `Next`, `Prev`, `Back`) move between
   states; a debounce filters double-counted dial clicks.
4. **Keep-awake audio** — Bluetooth earbuds go to sleep when no sound plays, and then their buttons
   stop reaching the PC. DialWheel plays silent audio to the headphones to keep the link alive.
5. **Actions** — modes send normal Windows input (scroll, keys, shortcuts), so they work in any app.

A log of every signal is written to `DialWheel-signals.log` — useful if a button isn't being
detected.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Pressing the bud does nothing | Make sure the buds are the active sound output. Check `DialWheel-signals.log` for `MEDIA SESSION button` lines. |
| One dial click moves two steps | Raise `DialDebounceMs` to `60`–`80`. |
| Dial goes the wrong way | Set `InvertDial = true`. |
| Buttons stop working after a while | The buds fell asleep — check the log shows `keep-awake audio: playing`. |

---

## Built with

C# · .NET Framework 4 · Windows Forms · Raw Input (HID) · Windows Media Session API · Core Audio

> The C# source code will be added to this repo soon. For now, use the ready-to-run exe in
> [`download/`](download/).

## Author

**Sachin Kumar** — [github.com/s-k-0-1](https://github.com/s-k-0-1)

## License

MIT
