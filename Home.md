# The pressure Cook Wiki

> **Navigation**: [Home](Home) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

---

## Overview
> **DECO3500 - Social & Mobile Computing**  
> **Semester 2, 2024**  
> **Team**: Spice Girls

The-pressure-cook is an interactive cooking collaboration system that uses:
- **Computer vision** (ArUco markers) to track tool usage across zones
- **Audio detection** to monitor noise levels during cooking
- **LED feedback** to signal task rotation and rule violations

**Target Users**: International students in shared accommodations  
**Core Problem**: Kitchen collaboration failures → social isolation  
**Solution**: Gamified system with visual prompts and fair task rotation

---

###  Project Overview
- **[Design Process Overview](Design-Process-Overview.md)** - Full design documentation (export to PDF for submission)
- **[Ethical Considerations](Ethical-Considerations.md)** - Privacy, accessibility, and social impact analysis

###  Stand-up Presentations
- **[Week 9 Stand-up](Stand-up-Week-9.md)** - First presentation (initial prototype)
- **[Week 12 Stand-up](Stand-up-Week-12.md)** - Final presentation (working system)

###  Technical Documentation
- **[System Architecture](WIKI-Architecture.md)** - Component breakdown and data flow
- **[Calibration Guide](WIKI-Calibration.md)** - Audio and camera setup procedures
- **[Development History](WIKI-History.md)** - Version evolution timeline
- **[Technical Debt](WIKI-TechnicalDebt.md)** - Known issues and proposed fixes

###  Supporting Materials
- [README](https://github.com/YongjianWan/The-Pressure-Cook/blob/main/README.md) – Quick start guide  
- [User Research Data](https://github.com/YongjianWan/The-Pressure-Cook/tree/main/Design/interview) – 5 user interviews + analysis  
- [User Testing Results](https://github.com/YongjianWan/The-Pressure-Cook/tree/main/Design/UserTesting%20Insights) – Week 11 testing report  
- [Code Archive](https://github.com/YongjianWan/The-Pressure-Cook/tree/main/Development/code-archive) – Development iterations

---

##  Project Summary

**Problem**: International students in shared accommodations struggle with kitchen collaboration, leading to social isolation and unfair task distribution.

**Solution**: Gamified IoT system using computer vision (ArUco markers) and audio detection to guide fair task rotation and maintain order during cooking sessions.

**Key Innovation**: Transform kitchen chores from isolating tasks into engaging social experiences through real-time feedback and structured turn-taking.

---

##  Team

| Member | Role | Contact |
|--------|------|---------|
| Anya Goel | UX Designer | anya.goel@student.uq.edu.au |
| Sammy Bugata | UX Researcher | s.bugata@student.uq.edu.au |
| Hezekiah Owuor | Hardware & Integration | h.owuor@student.uq.edu.au |
| Ann Chang | Project Manager | ann.cc.chang@student.uq.edu.au |
| Yongjian Wan (Aiden) | Software Developer | yongjian.wan@student.uq.edu.au |

---

##  Deliverables

### For Assessment
-  Conference poster (A2, printed)
-  Working prototype demonstration
-  Design process documentation (PDF)
-  Stand-up presentations (Weeks 9 & 12)
-  Individual reports (separate submission)

### Repository Structure
```
Stir-Wars/
├── README.md                    # Quick start guide
├── Design/                      # Research and design files
│   ├── interview/               # 5 user interviews + transcripts
│   └── UserTesting Insights/    # Week 11 testing analysis
├── Development/                 # Code and prototypes
│   ├── final-working-code/      # Current working version
│   └── code-archive/            # Development iterations
├── Wiki/                        # Documentation (this folder)
│   ├── Design-Process-Overview.md
│   ├── Ethical-Considerations.md
│   ├── Stand-up-Week-9.md
│   └── Stand-up-Week-12.md
└── config/                      # System configuration files
```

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

