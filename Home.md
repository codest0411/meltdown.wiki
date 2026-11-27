# ☢️ Welcome to the MELTDOWN Wiki (`v4.0.0`)

**MELTDOWN** (`meltdown-terminal`) is a stressful, fast-typing survival game that runs entirely in your terminal. You are the last operator on a failing space station—clear incoming alarms before their timers expire, manage your **Stress** and **Hull** meters, survive **3 Boss Fights**, and climb the **Endless Dread** leaderboard.

- **PyPI:** https://pypi.org/project/meltdown-terminal/
- **GitHub:** https://github.com/codest0411/meltdown
- **Current Version:** `v4.0.0`

---

## 📸 Visual Preview Gallery

<div align="center">

| Main Menu | 2-Column Reactor Cockpit |
|---|---|
| <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/main_menu.png" alt="MELTDOWN Main Menu" width="400"> | <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/gameplay.png" alt="MELTDOWN Gameplay Cockpit" width="400"> |
| **Boss Fight** | **Station Commendations** |
| <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/boss_fight.png" alt="MELTDOWN Boss Fight" width="400"> | <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/achievements.png" alt="MELTDOWN Achievements" width="400"> |
| **Sector Navigation** | **Field Manual (20 Alarms)** |
| <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/sector_map.png" alt="MELTDOWN Sector Navigation" width="400"> | <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/field_manual.png" alt="MELTDOWN Field Manual" width="400"> |
| **Replay Theater** | **Orbital Leaderboard** |
| <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/replay_theater.png" alt="MELTDOWN Replay Theater" width="400"> | <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/leaderboard.png" alt="MELTDOWN Leaderboard" width="400"> |
| **Lifetime Telemetry** | **System Settings** |
| <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/statistics.png" alt="MELTDOWN Statistics" width="400"> | <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/settings.png" alt="MELTDOWN Settings" width="400"> |
| **Mission Debrief** | **CRT Hazard Box Game Over** |
| <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/mission_debrief.png" alt="MELTDOWN Mission Debrief" width="400"> | <img src="https://raw.githubusercontent.com/codest0411/meltdown/main/assets/game_over.png" alt="MELTDOWN Game Over" width="400"> |

</div>

---

## 📦 Installation & Launch

### Recommended (`pipx`)
```bash
pipx install meltdown-terminal
meltdown
```

### Standard (`pip`)
```bash
pip install meltdown-terminal
meltdown
```

### Run as a Python Module (Windows / Any OS)
```bash
python -m meltdown
```

> **Windows Note:** `windows-curses` is installed automatically. If `meltdown.exe` is blocked by Windows Application Control, run `meltdown setup-shell` (or `python -m meltdown`).

### CLI Commands & Flags
| Command | Action |
|---|---|
| `meltdown` | Launch the game |
| `meltdown --record [PATH]` | Export an animated SVG replay on exit |
| `meltdown setup-shell` | Configure PowerShell `$PROFILE` function for `meltdown` |
| `meltdown --help` | Show controls, save path, and troubleshooting |
| `meltdown --version` | Show installed package version |

---

## 🎛️ Controls

| Key | Action |
|---|---|
| `Letters` / `Numbers` | Type your answer |
| `Enter` | Submit answer |
| `Backspace` | Delete character |
| `Esc` | Open Pause Menu (or go back in menus) |
| `Tab` | Switch active player (`P1` / `P2` in Co-op mode) |
| `Up` / `Down` | Navigate menus |
| `Ctrl + C` | Quit immediately |

---

## 🧠 All 20 Alarm Types

Answers are **case-insensitive** and can be submitted in **any order**.

| Alarm | How to Solve | Example |
|---|---|---|
| `TYPE` | Type the word shown | `REACTOR` → `reactor` |
| `REVERSE` | Type the word backwards | `CORE` → `eroc` |
| `SOLVE` | Calculate the math expression | `14 * 8` → `112` |
| `UNSCRAMBLE` | Rearrange the letters into the real word | `TCRAOER` → `reactor` |
| `MEMORIZE` | Remember the digits before they turn into `*****` | `48213` → `48213` |
| `SEQUENCE` | Find the next number in the arithmetic pattern | `4, 7, 10, 13, ?` → `16` |
| `BINARY` | Convert binary to decimal | `10110` → `22` |
| `MORSE` | Decode the Morse code word | `.-  .-.  -.-.` → `arc` |
| `DECODE` | Identify the word from two corrupted versions | `R#CT$R \| R$@CT#R` → `reactor` |
| `SEQ LOCK` | Remember the `U/D/L/R` sequence before it hides | `UDLRU` → `udlru` |
| `HEX/OCTAL` | Convert hexadecimal (`0x..`) or octal (`0o..`) to decimal | `0x2F` → `47` |
| `LOGIC GATE` | Evaluate boolean gate (`0` or `1`) | `1 XOR 0` → `1` |
| `PING/PORT` | Type the target port shown in the log | `ERR@CORE::PORT:8080` → `8080` |
| `TYPO HUNT` | Type the misspelled word in the pair | `ORBIT \| ORBXT` → `orbxt` |
| `VENT MASH` | Submit the short key 3 times to vent | `VENT (3 left)` → `vent` (×3) |
| `REGEX` | Type any string matching the pattern | `MATCH ^[a-z]{2}[0-9]{2}$` → `ab12` |
| `SYMBOL` | Map symbols (`1:^ 2:* 3:# 4:@`) to digits | `^ * # ^` → `1231` |
| `CHECKSUM` | Sum all digits of the packet ID | `PKT-4819 (SUM)` → `22` |
| `CIPHER +1` | Decode Caesar +1 shifted word (-1 each letter) | `BQQMF` → `apple` |
| `DUAL-LOCK` | Clear Stage 1 word, then Stage 2 word | `CORE` → `WARP` |

---

## 📈 Levels, Hazards, Perks & Bosses

- **7 Handcrafted Levels + Endless Dread:** Escalating spawn rates, timers, display glitches, and alarm surges.
- **Station Hazards (Level 3+):** `Overheat` (occasional dropped keystrokes), `EMP Flicker` (hidden alarm labels), `Radiation Leak` (hull drain until `PURGE`), and `Low Oxygen` (faster stress until `OXYGEN`).
- **Reactor Bay Upgrade Draft (Perks):** Draft 1 of 3 permanent upgrades (`Auto-Coolant`, `Reinforced Bulkhead`, `Buffer Shield`, `Quick Fingers`, `Power-up Magnet`).
- **Sector Navigation:** Choose between `CRYO BAY` (`0.75x` stress), `REACTOR SPINE` (`+35%` score), and `CARGO LOCK` (`+15%` hull) between levels.
- **3 Boss Fights:** *The Sentinel*, *The Guardian*, and *The Core* (also playable back-to-back in **Boss Rush**).

---

## 👥 Game Modes & Challenges

- **Solo:** Standard 7 levels, 3 bosses, and Endless Mode (with optional **Mutators**: *Glass Cannon*, *Blindfold*, *Turbo*).
- **Co-op (2 Players):** Shared terminal; `Tab` switches between `P1` and `P2`.
- **Versus & LAN / Room-Code Versus:** Play the same seed locally or across a network using an IP or shared Room Code (`ALPHA1`).
- **Boss Rush / Practice / Custom Sandbox:** Fight all 3 bosses back-to-back, drill any single alarm type, or share `SBX-...` Sandbox config codes.
- **Daily & Weekly Challenges:** Global date-seeded Daily run and ISO-week seeded Weekly Mutator run.
- **Replay Theater & Ghost Racing:** Watch saved runs at `1x`/`2x`/`4x`, race your personal-best Ghost bar live, and export animated SVG replays.

---

## 🧩 Custom Word Packs & Plugins

- **Custom Word Packs:** Add one word per line to `~/.meltdown/words.txt` and toggle **Custom Word Pack** in Settings.
- **Custom Alarm Plugins:** Drop a `.py` file into `~/.meltdown/plugins/` exporting `register_alarms()` returning `{kind: (label, generator_fn)}`.

---

## 💾 Save Data & Troubleshooting

- **Save Location:** `~/.meltdown/data.json` (override with `MELTDOWN_DATA_DIR`).
- **Replays & Run Cards:** `~/.meltdown/replays/last_run.json`, `~/.meltdown/last_run_card.md`, and `~/.meltdown/last_run.svg`.
- **Terminal Too Small:** Resize your terminal window to at least **80 × 24** (use **96 × 22+** for the 2-column Reactor Telemetry cockpit).
