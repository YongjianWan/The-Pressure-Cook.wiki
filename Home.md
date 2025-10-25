# The Pressure Cook Wiki
> **DECO3500 - Social & Mobile Computing**  
> **Semester 2, 2024**  
> **Team**: Spice Girls

---

The-pressure-cook is an interactive cooking collaboration system that uses:
- **Computer vision** (ArUco markers) to track tool usage across zones
- **Audio detection** to monitor noise levels during cooking
- **LED feedback** to signal task rotation and rule violations

**Target Users**: International students in shared accommodations  
**Core Problem**: Kitchen collaboration failures → social isolation  
**Solution**: Gamified system with visual prompts and fair task rotation

---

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
| Anya Goel | UX Designer, Software and Hardware Developer | anya.goel@student.uq.edu.au |
| Sammy Bugata | UX Designer, Software and Hardware Developer | s.bugata@student.uq.edu.au |
| Hezekiah Owuor | Software Developer | h.owuor@student.uq.edu.au |
| Ann Chang | UX Researcher | ann.cc.chang@student.uq.edu.au |
| Yongjian Wan (Aiden) | Github Manager | yongjian.wan@student.uq.edu.au |

---

### Repository Structure
```
The-Pressure-Cook/
├── README.md                    # Quick start guide
├── Design/                      # Research and design files
│   ├── interview/               # 5 user interviews + transcripts
│   └── UserTesting Insights/    # Week 11 testing analysis
├── Development/                 # Code and prototypes
│   ├── final-working-code/      # Current working version
│   └── code-archive/            # Development iterations
└── config/                      # System configuration files
```


---

**Key Features**:
-  Non-blocking LED state machine (Arduino)
-  Real-time marker tracking (OpenCV ArUco)
-  Adaptive audio threshold (manual calibration)
-  Cross-platform compatibility (Mac-only)
-  Persistent configuration (manual copy-paste)

---


## Version Information

**Current**: `final-working-code/` (no-quiet-only-loud-merged.py)  
**Alternative**: `final-with-timer-21oct/` (time-up-merged.py)  
**Status**: Demo build for DECO3500 presentation  
**Platform**: macOS 14.x, Python 3.11, Arduino IDE 2.x

---
## Team Contributions

**Ann Chang**  
- Researched the initial problem domain  
- Conducted four user interviews and derived key insights  
- Developed the code linking the laptop to the phone camera  

**Anya Goel**  
- Co-led UX design and wireframe iterations
- Conducted Week 9 and Week 11 usability testing sessions  
- Synthesized user feedback into actionable design improvements  
- Developed Arduino LED system for task rotation and camera tracking for counter mess detection  
- Built fallback simulations and final countdown logic in python
- Edited and finalized all promotional materials for the tradeshow  
- Finalized GitHub documentation  

**Hezekiah Owuor**  
- Contributed to early research and user interviews  
- Developed the sound detection component to monitor and respond to high noise levels  

**Sammy Bugata**  
- Co-led UX design and wireframe iterations  
- Conducted Week 9 and Week 11 usability testing sessions  
- Integrated user feedback into the design process  
- Developed Arduino LED system for task rotation and camera tracking for counter mess detection  
- Built fallback simulations and final countdown logic in python
- Edited and finalized promotional for the tradeshow  
- Finalized GitHub documentation  

**Yongjian Wan (Aiden)**  
- Managed GitHub repository by helping to resolve merge conflicts and ensured file consistency  
