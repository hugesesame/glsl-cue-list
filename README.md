# GLSL Cue List

**Play GLSL shaders as cues, one GO at a time.**
Line up your shaders like the cues of a show, then press GO to play them on a projector or a second screen. It runs in your browser, in a single file.

**[▶ Open the app](https://hugesesame.github.io/glsl-cue-list/)** · [日本語の README はこちら](README.ja.md)

![The control window, in the middle of the sample show](assets/control.png)

> **Version 0.9.** Every feature works and is tested, but the app has not run a real show yet. Rehearse with your own projector or screen before you rely on it.

## Why this exists

In theater and live shows, the operator runs the show from a cue list: everything is prepared in advance, and during the show they only press GO. That keeps the show calm. GLSL Cue List brings that to shaders, for concerts, theater, dance, and VJ sets.

It is a sibling of [ZERO to ONE](https://github.com/hugesesame/zero-to-one-glsl), a GLSL course for beginners, and works with [Show Tracks](https://github.com/hugesesame/show-tracks) over MIDI. Write a shader in ZERO to ONE, then play it here.

## Features

- **GO and STOP**: `Space` plays the next cue, `Esc` fades to black. Press `Esc` twice to cut to black.
- **Cut or crossfade** for each cue (0–60 seconds).
- **Pages** split a show into scenes or songs. At the end of a page, the show either moves on to the next page or stops.
- **Memos for the operator**, like "GO on the first beat of the chorus". The memo of the next cue is shown in large text above the list.
- **Thumbnails**: a small picture of each cue, so you can find it at a glance.
- **Output window** for the projector or second screen. It draws the shaders itself, in fullscreen.
- **MIDI remote**: Note 60 is GO and Note 61 is STOP. You can also set your own keys, pads or foot switches with Learn. Show Tracks or other show apps can trigger cues through the IAC Driver on a Mac.
- **Built for the show**:
  - Every cue is compiled when the show opens, never for the first time during the show.
  - Cues with errors are marked before you start.
  - If you break a shader while editing, the output keeps the last version that worked.
  - In fullscreen, `Esc` is still STOP.
  - If the app is open in two tabs, only one of them runs the show.
- **Undo** for every edit. GO and STOP are never undone.
- **Shadertoy-compatible** code: `mainImage`, `iTime`, `iResolution`, `iMouse`, `iFrame`. Errors are explained in plain words.
- **Show files**: export and import a `.json` file with all the shader code inside.
- **Help** in the current language, and **English / 日本語** at any time.
- Your show is saved in your browser. No account, no install, no tracking.

## Quick start

1. [Open the app](https://hugesesame.github.io/glsl-cue-list/). A short demo show is ready.
2. Click **Output Window**. Drag the new window to the projector or second screen, then double-click it for fullscreen.
3. Press `Space` to GO and `Esc` to STOP.

To try a bigger show, download [`samples/sample-show.json`](samples/sample-show.json) (or the Japanese [`sample-show-ja.json`](samples/sample-show-ja.json)), then open it with **Import…**. It is a small concert in four pages and nine cues, with memos. The screenshots here come from it.

## Screenshots

**The output window**: "Grid Horizon" from the sample show

![The output window showing a grid floor and a striped sun](assets/output.png)

**MIDI remote**: GO and STOP from a key, a pad, a foot switch or another app

![The MIDI remote panel](assets/midi.png)

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | GO: play the NEXT cue |
| `Esc` | STOP: fade to black. Twice: cut to black |
| `↑` `↓` | Choose the NEXT cue |
| `⌥↑` `⌥↓` (`Alt`) | Open the page before / after |
| `⌘↑` `⌘↓` (`Ctrl`) | Move the chosen cue up / down |
| `⌘Delete` (`Ctrl`) | Delete the chosen cue |
| `⌘Z` / `⇧⌘Z` (`Ctrl+Z` / `Ctrl+Y`) | Undo / Redo |
| `F` | Fullscreen on / off |

## Run it locally

The whole app is a single file with no dependencies and no build step.

1. Download [`index.html`](index.html)
2. Open it in your browser

It needs **WebGL2**. **Chrome or Edge** is recommended: they are needed for MIDI, for keeping `Esc` as STOP in fullscreen, and for choosing where to save exported files. Other browsers can still play a show.

## Credits

- Plasma, Kaleidoscope, Tunnel and Aurora come from [ZERO to ONE](https://github.com/hugesesame/zero-to-one-glsl).
- The way of working is inspired by the cue lists used in theater and live shows.

## License

[MIT](LICENSE) © 2026 hugesesame
