# The pressure Cook Technical Wiki

> **Navigation**: [Home](WIKI.md) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

---

## Overview

Stir-Wars is an interactive cooking collaboration system that uses:
- **Computer vision** (ArUco markers) to track tool usage across zones
- **Audio detection** to monitor noise levels during cooking
- **LED feedback** to signal task rotation and rule violations

**Target Users**: International students in shared accommodations  
**Core Problem**: Kitchen collaboration failures → social isolation  
**Solution**: Gamified system with visual prompts and fair task rotation

---

## Quick Links

### For Users
- [Quick Start Guide](README.md#running-3-step-calibration)
- [Troubleshooting](README.md#troubleshooting)
- [Hardware Requirements](README.md#prerequisites)

### For Developers
- [System Architecture](WIKI-Architecture.md) - Component breakdown and data flow
- [Calibration Internals](WIKI-Calibration.md) - How threshold detection works
- [Development History](WIKI-History.md) - Version evolution and decisions
- [Technical Debt](WIKI-TechnicalDebt.md) - Known issues and proposed fixes

---

## System at a Glance
```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Camera    │────▶│    Python    │────▶│   Arduino   │
│ (ArUco IDs) │     │  Main Script │     │ (LED Strip) │
└─────────────┘     │              │     └─────────────┘
                    │              │
┌─────────────┐     │              │
│ Microphone  │────▶│ sound-       │
│ (Amplitude) │     │ calibrate.py │
└─────────────┘     └──────────────┘
```

**Key Features**:
-  Non-blocking LED state machine (Arduino)
-  Real-time marker tracking (OpenCV ArUco)
-  Adaptive audio threshold (manual calibration)
-  Cross-platform compatibility (Mac-only)
-  Persistent configuration (manual copy-paste)

---

## Documentation Status

| Page | Status | Last Updated |
|------|--------|--------------|
| README |  Complete | Oct 2025 |
| Architecture |  Complete | Oct 2025 |
| Calibration |  Complete | Oct 2025 |
| History |  Complete | Oct 2025 |
| Technical Debt |  Complete | Oct 2025 |

---

## Version Information

**Current**: `final-working-code/` (no-quiet-only-loud-merged.py)  
**Alternative**: `final-with-timer-21oct/` (time-up-merged.py)  
**Status**: Demo build for DECO3500 presentation  
**Platform**: macOS 14.x, Python 3.11, Arduino IDE 2.x

---

*This wiki documents the system as-is, including known limitations.  
For production use, significant refactoring would be required.*