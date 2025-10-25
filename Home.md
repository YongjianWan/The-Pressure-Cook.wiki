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

**Anya Goel**: Led UX design process including wireframe iterations (v1-v3), created conference poster and demo video, conducted Week 11 usability testing sessions (5 participants), synthesized user feedback into actionable improvements.

**Sammy Bugata**: Conducted user research phase including 5 initial interviews, transcribed and analyzed qualitative data, drafted ethical considerations document, managed GitHub repository structure and documentation standards.

**Hezekiah Owuor**: Hardware integration including Arduino firmware development (LED state machine), sensor network assembly (camera + microphone + Arduino), on-site calibration procedures, demo setup and troubleshooting at Week 9/12 presentations.

**Ann Chang**: Project management including timeline coordination, user recruitment for research and testing, literature review on CSCW and location-aware systems, drafted design process overview and stand-up presentations.

**Yongjian Wan (Aiden)**: Software development including Python main script (OpenCV + audio + serial integration), calibration tools (audio threshold + zone editor), technical documentation (architecture, technical debt), Git workflow management and code review.

**Collaborative Decisions**: Technology stack selection (Week 4), design iteration pivots (Week 6), final feature prioritization (Week 8), all made through team consensus during weekly meetings.

