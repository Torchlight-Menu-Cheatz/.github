<p align="center"><sub><a href="#tabs">Tabs</a> — <a href="#spec">Spec</a> — <a href="#run">Running it</a> — <a href="#words">Keywords</a></sub></p>

<h1>Torchlight Menu Cheatz</h1>

[![Download Torchlight Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Affix filters, price checks and map layers — the maths an ARPG asks for.**

A menu for Torchlight: a loot filter that reads affixes, a build calculator that matches what is on screen, and a map layer for layouts, objectives and price references.

<a id="spec"></a>
## Spec

| | |
|---|---|
| Build | menu with loot filter and build layers for an ARPG |
| Target | Torchlight on Windows 10 / 11, 64-bit |
| Architecture | External menu — game process not modified |
| Executable | `Menu.exe` |
| Config | plain text in `config/` |
| Tabs | four, eight options each |
| Edition | 2026 |
| Status | Concept build |

ARPGs are decided in the filter and the build screen, not in the fight. A filter that misses a rare affix costs more than a slow reaction ever will, and a build that looks fine in a planner can be wrong for the content you are running. The menu puts both numbers where you can see them.

<a id="tabs"></a>
## Menu tabs

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Aim trace readout showing the last engagement inside the menu
- Humanized micro-movement instead of a hard snap
- Silent aim option that lands hits without a visible snap
- Visibility check so the assist never engages through geometry
- Aimbot tab with an adjustable FOV radius in pixels
- Per-weapon aim profiles switched with a hotkey
- Per-profile smoothing so a sniper and a rifle never share a curve
- Target switching behaviour — nearest, lowest health, first seen

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Preset cycling hotkey for different engagement ranges
- Visibility state — visible, occluded, last known
- Last-known-position ghosts that fade after a few seconds
- Minimal mode — two colours, boxes only, one hotkey
- Glow outline as an alternative to boxes
- Skeleton rendering with joint points
- Distance markers in metres with a configurable cap
- Name labels with team and enemy colour separation

</details>

<details>
<summary><b>💰 Loot & filter</b> — 8 options</summary>

- Per-league filter profiles
- Filter rules editable as plain text
- Unique and set item alerts
- Price reference from a local snapshot
- Affix highlighting with tier colouring
- Stash tab scanning summary
- Crafting base highlighting
- Per-slot value estimate

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Hotkey editor with conflict detection
- Tabs with a search box across every module
- Multi-profile slots for different playstyles
- Panic key that resets every tab to default
- Portable folder layout — move it, back it up, delete it
- Config export and import as a single file
- Automatic config backup before every update
- Log rotation so long sessions stay readable

</details>

## What changed in 2026

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

<a id="run"></a>
## Running it

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Torchlight and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

Extract outside Program Files, launch `Menu.exe` as Administrator, start the game, press the menu key, enable one tab at a time. Save the profile once it feels right — that is what makes the next session instant.

## Files

```text
torchlight-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Needs

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## If it misbehaves

- **Menu does not open** → run as Administrator, check antivirus exclusions.
- **Overlay invisible** → start the menu before the game window exists.
- **Frames drop** → lower vision draw distance, disable skeletons.
- **Keys dead** → keep the game focused, check the hotkey editor for conflicts.
- **Settings lost** → the folder is read-only; move it somewhere you own.

<a id="words"></a>
## Keywords

torchlight menu cheatz, torchlight menu cheats, torchlight cheat menu, torchlight mod menu, torchlight menu, torchlight cheats, torchlight hacks, torchlight cheat panel, torchlight cheat download, torchlight menu download 2026, torchlight cheats 2026, torchlight esp, torchlight esp download, torchlight loot filter, torchlight loot filter download, torchlight price check

torchlight price check download, torchlight map overlay, torchlight map overlay download, torchlight stash helper, torchlight stash helper download, torchlight trainer, torchlight trainer download, torchlight cooldown tracker, torchlight cooldown tracker download, torchlight auto loot, torchlight auto loot download, torchlight mod menu download, torchlight cheat panel download, torchlight external tool, torchlight external tool download, torchlight affix filter

torchlight affix filter download, torchlight cheat features, torchlight menu tabs, torchlight cheat overlay, torchlight external overlay, torchlight cheat config, torchlight cheat profile, torchlight menu settings, torchlight cheat guide, torchlight cheat setup, torchlight cheat tutorial, torchlight cheat not working, torchlight cheat update, torchlight cheat reddit, torchlight cheat github, torchlight cheat working

torchlight menu cheatz download, torchlight best cheats, torchlight cheat pc, torchlight cheat windows 10, torchlight cheat windows 11, torchlight cheat system requirements

[![Download Torchlight Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<sub>Torchlight Menu Cheatz · 2026</sub>
