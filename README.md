# TyperGym

[![Zero Dependencies](https://img.shields.io/badge/dependencies-zero-emerald.svg)](#technical-architecture)
[![Single File](https://img.shields.io/badge/architecture-single--file%20HTML-blue.svg)](#running-locally)
[![Hosted on Netlify](https://img.shields.io/badge/hosted%20on-Netlify-00C7B7.svg)](#deployment)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](#license)

![alt text](https://github.com/claud2893/TyperGym/blob/main/screenshot.png?raw=true)

**TyperGym** is a minimalist, open-source touch-typing trainer built to increase typing speed and eliminate recurring errors through real-time keystroke telemetry, ergonomic finger mapping, and adaptive weak-area drills.

> **Live App:** [typergym.netlify.app](https://typergym.netlify.app)

---

## Key Features

- **Multi-Layout Support & Physical Key Geometry:** Full support for **ANSI (US QWERTY)**, **ISO-IT (Italian)**, **ISO-UK (British)**, **ISO-DE (German QWERTZ)**, and **ISO-FR (French AZERTY)**. Switching layouts dynamically adapts the visual keycaps, physical ANSI/ISO key geometry, finger assignments, and language-specific word banks.
- **Initial Diagnostic Assessment:** Starts with a layout-adapted passage that measures baseline Words Per Minute (WPM), accuracy, and per-key inter-keystroke latency.
- **Performance Heatmap & Finger Guide Schema:**
  - **Performance Heatmap:** Color-codes tested keys (strong, moderate, weaker area) with hover tooltips displaying exact accuracy percentages, average latency in milliseconds, and assigned finger.
  - **Finger Guide Schema:** Toggles the visualizer into a color-coded touch-typing reference showing proper finger-to-key mapping across all 8 fingers and thumbs.
- **8-Zone Finger Breakdown & Ergonomic Tips:** Aggregates accuracy and speed across all 8 finger zones (`Left/Right Pinky`, `Ring`, `Middle`, `Index`) and provides actionable posture and home-row return tips tailored to your specific weak keys.
- **Targeted Weak-Area Drills & Delta Tracking:** Automatically generates custom practice passages weighted heavily toward your weakest keys and reports before-and-after accuracy and latency deltas upon completion. When no weak areas remain, TyperGym seamlessly transitions to general practice sessions.
- **100% Ephemeral & Private:** Runs completely in browser memory with zero cookies, `localStorage`, trackers, or external backend calls. Closing or reloading the tab resets all session data, and a one-click **Reset & New Test** button lets you recalibrate anytime.

---

## Running Locally

Because **TyperGym** is engineered as a self-contained, zero-build single HTML file, you do not need Node.js, `npm`, Python, or a local web server to run it:

1. Download the `TyperGym.html` file from this repository (or click **Code → Download ZIP** and extract it).
2. Double-click `TyperGym.html` (or right-click and choose **Open With**) to launch it directly in any modern web browser (Chrome, Firefox, Edge, Safari, Brave).

---

## Technical Architecture

### Tech Stack
- **Core:** Semantic HTML5 & Vanilla JavaScript (`ES6+`, encapsulated inside an IIFE with strict mode enabled)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (via Play CDN) with custom CSS variables and keyframe animations
- **Typography:** [Inter](https://fonts.google.com/specimen/Inter) (UI) & [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (typing prompt and keycaps)
- **Storage:** Pure in-memory JavaScript state object (`state`), guaranteeing zero persistence across browser sessions

### Precision Keyboard Grid System
The interactive keyboard visualizer is rendered dynamically on a **60-column CSS Grid** (`grid-template-columns: repeat(60, minmax(0, 1fr))`), where standard $1\text{u}$ keycaps span 4 columns:
- **ANSI (61 keys):** Standard $2.25\text{u}$ Left Shift, $1.5\text{u}$ Backslash, and $2.25\text{u}$ rectangular Enter.
- **ISO (62 keys):** Split $1.25\text{u}$ Left Shift + $1\text{u}$ adjacent extra key, plus a two-row seamless L-shaped ISO Enter key.

### Telemetry & Weak-Area Detection Engine
1. **Timing Resolution:** Uses `performance.now()` to capture sub-millisecond timestamps on each printable `keydown` event. Inter-keystroke intervals outside the active typing window ($< 15\text{ ms}$ or $> 2500\text{ ms}$) are excluded so AFK pauses do not skew latency metrics.
2. **Speed & Accuracy:**
   $$\text{WPM} = \frac{\text{Correct Characters} / 5}{\text{Elapsed Minutes}}$$
   Accuracy accounts for total keystrokes including mistakes corrected via `Backspace`.
3. **Weak-Key & Weak-Zone Thresholds:**
   - **Weaker Key:** Triggered when a key's accuracy is $< 92\%$ **or** its average latency exceeds $1.28 \times \text{median latency}$ (with a minimum floor of $> 165\text{ ms}$).
   - **Weaker Finger Zone:** Triggered when a finger zone ($\ge 2$ attempts) has accuracy $< 93\%$ **or** average latency $> 1.22 \times \text{median latency}$ (and $> 165\text{ ms}$).
4. **Adaptive Exercise Generation:** Words from the active layout's dictionary are scored by weak-character density; targeted drills prioritize multi-match words ($\approx 65\%$) and single-match words ($\approx 27\%$) while sprinkling weak punctuation symbols when needed.

---

## License

This project is open source and available under the [MIT License](LICENSE).
