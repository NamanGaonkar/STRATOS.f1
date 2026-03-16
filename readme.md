# STRATOS.f1

> **Built by Naman** — a die-hard Max Verstappen fan 🏆 who wanted a proper mission-control style F1 replay tool, not just a data table.

A real-time F1 race replay and telemetry desktop app. Watch every car move around the track, follow driver gaps live, and dig into telemetry — all powered by FastF1 data.

---

## Screenshots

![Session Selector](resources/1.png)

![Race Replay](resources/2.png)

---

## What It Does

- **Live Race Replay** — All 20 cars rendered as dots on the actual circuit layout, moving in real time frame by frame
- **Driver Highlight** — Click any driver dot to pull up their HUD card: name, team, gap, tyre, lap
- **Leaderboard Panel** — Live-updating race order with intervals and tyre info, just like the F1 TV broadcast overlay
- **Telemetry Charts** — Speed, throttle, and brake overlays; compare any two drivers lap-by-lap
- **Session Selector** — Pick any race from 2018 to 2026, full calendar with quali and sprint support
- **Smart Caching** — First load fetches from FastF1, every repeat launch hits the local pickle cache (near instant)
- **F1 Theme** — Dark background, F1 red buttons, team blue accents — looks the part

---

## Quick Start

**Requirements:** Python 3.13 (not 3.14 — pymunk wheel does not build on 3.14 yet)

```bash
# Install deps
py -3.13 -m pip install -r requirements.txt

# Launch
py -3.13 main.py
```

Or just double-click **`launch_stratos.bat`** — wired to Python 3.13 automatically.

---

## Tech Stack

| Layer | Tech |
|---|---|
| Replay Engine | Python Arcade 3.3+ |
| GUI Selector | PySide6 |
| F1 Data | FastF1 3.8+ |
| Data processing | pandas, numpy, scipy |
| Telemetry charts | matplotlib |

---

## Project Structure

```
stratos/
├── main.py                    # Entry point
├── launch_stratos.bat         # One-click launcher (Python 3.13)
├── src/
│   ├── f1_data.py             # Data engine — session load, caching, telemetry
│   ├── run_session.py         # Replay launcher
│   ├── gui/
│   │   ├── race_selection.py  # PySide6 session picker (the STRATOS.f1 menu)
│   │   └── settings_dialog.py
│   ├── interfaces/
│   │   ├── race_replay.py     # Arcade race replay window
│   │   └── qualifying.py      # Qualifying replay
│   └── ui_components.py       # Arcade UI widgets (leaderboard, telemetry panels)
├── resources/                 # App screenshots and assets
└── computed_data/             # Auto-generated pickle cache (speeds up repeat loads)
```

---

## Feature Backlog

- [ ] Driver trailing ghost trail on replay map (last 5 seconds of movement)
- [ ] Cached session badge in selector — green dot next to already-downloaded races
- [ ] 2026 power unit energy deployment tracker
- [ ] Strategy simulation panel (pit windows, undercut probability)
- [ ] Active aero mode transition analysis (high-drag vs low-drag phases)
- [ ] Corner-level comparison (downshift and braking markers)

---

*"why i made this ? i just love MV3 and F1."* — Naman
