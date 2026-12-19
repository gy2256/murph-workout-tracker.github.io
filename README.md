# MURPH // Hero Workout Web Tracker

A lightweight, single-file web app for tracking the **Murph** Hero Workout—built for both desktop and mobile browsers with zero dependencies and offline-ready local persistence.

> *"In memory of Navy SEAL Lt. Michael Murphy, 29, KIA in Afghanistan on June 28, 2005 during Operation Red Wings."*

## Workout Structure

1. **Phase 01 — Opening Run**: 1 Mile Insertion
2. **Phase 02 — Strength Circuit**: 100 Pull-ups, 200 Push-ups, 300 Squats (partitioned via **Cindy 5-10-15** or a **Custom Circuit**)
3. **Phase 03 — Final Run**: 1 Mile Extraction

## Features

- **Single-File, Zero Dependencies**: Everything (HTML, CSS, SVG icons, JavaScript) lives in `index.html`—no build step, frameworks, or external CDNs.
- **Responsive Tactical UI**:
  - **Mobile Portrait**: Full-width header timer, touch-friendly controls (`touch-action: manipulation`), safe-area insets, and bottom-sheet settings.
  - **Desktop / Tablet / Landscape**: Compact header with inline timer, two-pane HUD layout, and keyboard shortcuts.
- **Drift-Free Timer & Screen Wake Lock**: Uses wall-clock timestamps so elapsed time stays accurate even if the tab is backgrounded or the phone locks, and requests the Screen Wake Lock API while running.
- **Mission Config**: Switch between **Full Murph** (`100 / 200 / 300`), **Half Murph** (`50 / 100 / 150`), or custom rep targets, plus **Cindy (5-10-15)** or custom per-set partitions.
- **Undo & Session Recovery**: Undo up to 25 logged sets; active workout state and settings are saved automatically to `localStorage`.

## Desktop Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `Enter` | Log current set / Complete run |
| `Space` | Start or hold timer |
| `Z` | Undo last logged set |
| `Esc` | Close open modal |

## Usage

### Run Locally
Open `index.html` directly in any modern browser, or serve it locally:

```bash
python3 -m http.server 8000
```

### Deploy on GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
3. Open the published URL on your computer or phone browser (and optionally use **Add to Home Screen** on mobile).
