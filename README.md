# ECHOBREACH: The Signal Cartel
![Lazarus Supported](https://img.shields.io/badge/Lazarus-Supported-blue.svg)
![FPC Supported](https://img.shields.io/badge/FPC-Supported-yellow.svg)
![BGRABitmap](https://img.shields.io/badge/Dependency-BGRABitmap-brightgreen.svg)

> **An Acoustic Cyber-Warfare Simulator**

Retro hacking simulator set in alternate 1998. Infiltrate corporate networks that transmit data through encoded sound-wave frequencies (**Acoustic Mesh**) instead of fiber optics. You are a **Phreaker** with access to **ECHO-OS** — track spectrum anomalies, decrypt secrets from sound waves, and bring down The Signal Cartel before Tracers find you.

---
<img width="944" height="500" alt="image" src="https://github.com/user-attachments/assets/a6490289-e40b-4c30-9009-53c348499474" />

## 🎮 Gameplay

Multi-tasking between visual analysis and text commands:

- **Recon** — `scan_freq -range 20-50` detects passing audio signals
- **Audio Phreaking** — Oscilloscope Mode reveals hidden data in spectrum noise; use `apply_filter -bandpass 400` or `modulate_phase -invert`
- **Intrusion** — SSH, manual SQL injection, `deploy_bot -target 192.168.x.x`
- **Risk Management** — Actions raise Trace Route & CPU load; use `bounce_ip` before stealth runs out

---

## 🖥️ UI (3 Panels)

| Panel | Function |
|---|---|
| **Header** | CPU/RAM/Network bars, active proxy IP (phosphor green), Stealth/Trace Meter (neon red, blinks when traced) |
| **CRT Screen** | Topology Map (network nodes + vector lines) & Oscilloscope Mode (real-time 2D waveforms, glassmorphism pop-ups) |
| **Command Line** | Monochrome terminal (black/green), blinking cursor, scrolling logs, stdout/stderr |

---

## 🛠️ Tech Stack

- **BGRABitmap & LCL** — UI canvas, anti-aliased vector rendering, glassmorphism, CRT shader effects
- **TAChart** — Oscilloscope Mode: real-time waveforms, scatter plots, heatmaps
- **BASS Audio Engine** — DSP engine: async FFT analysis, signal modulation (pitch, filters)
- **mORMot 2** — Async networking simulation (DDoS, port scans) without blocking UI thread
- **SQLite3** — Virtual File System (directories, emails, hashes); real queries on SQL injection
- **Generics.Collections** — Command queues, syntax auto-complete, active node lists

---

## ⚠️ Risk Mitigation

1. **DSP ↔ UI Sync** — Decimation + lock-free ring buffer; `TFastLineSeries`; `TThread.Queue` instead of `TTimer`
2. **BGRABitmap CPU Load** — Pre-rendered blur cache for glassmorphism; `InvalidateRect` region updates; optional BGRAOpenGL fragment shader
3. **Event-Loop Blocking** — Full async mORMot invocation + Pub/Sub pattern with `Synchronize`
4. **Command Parser** — State-machine Lexer + Command Pattern (`TCustomTerminalCommand`); hybrid storage (Generics in-memory + SQLite3 auto-save every 30s)
5. **Cross-Platform / High-DPI** — LCL Hi-DPI scaling, `Anchors`/`Align`/`TFlowPanel`; dynamic library loading (`LoadLibrary`/`dlopen`)

---

## BUILDING FROM SOURCE

1. Ensure **Lazarus IDE** and the **Free Pascal Compiler (FPC)** are installed.
2. Open `EchoBreach.lpi` in Lazarus.
3. Select **Run → Cleanup and Build** (`Shift + F9`), or press **Run** (`F9`).


## License

This project is licensed under the GNU General Public License v3.0 — see the [LICENSE](LICENSE) file for details.  
*(Note: `BASS` audio library is subject to its own licensing terms by Un4seen Developments.)*
