# Stand-up Presentation - Week 9

**Date**: October 14, 2024  
**Team**: Spice Girls  
**Attendees**: Anya Goel, Sammy Bugata, Hezekiah Owuor, Ann Chang, Yongjian Wan + Tutor


---
> **Navigation**: [Home](Home) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

## What We Did (Weeks 1-8)

### User Research (Weeks 1-3)
**Lead**: Sammy Bugata, Ann Chang

- Conducted **5 semi-structured interviews** with international students in shared accommodations
- Synthesized findings using thematic analysis (affinity mapping)
- Identified 3 core pain points: task distribution inequity, skill disparity, missed cultural exchange opportunities

**Key Insight**: Kitchen collaboration fails not from lack of willingness but absence of clear structure. Users want to cooperate but don't know how to initiate/maintain fair participation.

---

### Literature Review (Weeks 2-4)  
**Lead**: Ann Chang

- Reviewed 8 papers on CSCW (Computer-Supported Cooperative Work)
- Key frameworks identified:
  - Schmidt & Bannon (1992): Awareness in collaborative systems
  - Dey (2001): Context-aware computing (location framework)
  - Weiser & Brown (1996): Calm technology principles
- Established theoretical foundation: social translucence + location-dependent behavior

---

### Design Iterations (Weeks 3-6)
**Lead**: Anya Goel

**Version 1 (Paper prototype)**: Manual timer + task cards  
- Tested with 3 users → Issue: Ignored during busy cooking moments

**Version 2 (Smartphone app)**: Digital tasks + voice prompts  
- Tested with 2 users → Issues: Hygiene concerns (phones near food), voice prompts felt intrusive

**Version 3 (IoT system)**: LED feedback + ArUco markers + audio detection  
- Positive reception in Week 6 informal testing
- Decision: Proceed with hardware implementation

---

### Technical Implementation (Weeks 4-8)
**Lead**: Hezekiah Owuor, Yongjian Wan

**Hardware Assembly**:
- Arduino Uno + WS2812B LED strip (30 pixels)
- USB camera (Logitech C920) + ArUco markers (DICT_4X4_50)
- USB microphone (Blue Yeti) for noise detection

**Software Development**:
- Python main script: OpenCV ArUco detection + sounddevice audio + pyserial communication
- Arduino firmware: Non-blocking LED state machine (5 states)
- Calibration tools: Audio threshold tool + camera zone editor

**Current Status (Week 8)**:
-  Task rotation timer functional (60s intervals)
-  Tool tracking working (3 zones: TABLE, TRAY, PLATE)
-  Noise monitoring operational (RMS→dBFS conversion)
-  Platform-specific (macOS only, needs Windows testing)

---

### Documentation (Weeks 1-8)
**Lead**: Sammy Bugata, Yongjian Wan

- GitHub repository structure established (README + Wiki)
- Technical documentation: Architecture, calibration guide, development history
- User research data organized (transcripts + analysis)

---

## What We'll Do (Weeks 9-12)

### User Testing (Week 10-11)
**Lead**: Anya Goel, Sammy Bugata

- Recruit **5 target users** (international students in shared housing)
- **Protocol**: 15-min guided cooking task (fruit salad prep) + 10-min interview
- **Metrics**: Task completion time, self-reported fairness (1-5 scale), tool misplacement incidents
- **Goal**: Identify usability issues, validate design decisions

---

### System Refinement (Weeks 9-11)
**Lead**: Hezekiah Owuor, Yongjian Wan

**Priority fixes based on Week 8 informal feedback**:
1. Extend task rotation interval (60s → 70s, users felt rushed)
2. Recalibrate audio thresholds (too sensitive to normal cooking sounds)
3. Add visual guide for marker placement (users confused which tools need markers)

**Technical debt to address**:
- Cross-platform serial port detection (Windows compatibility)
- Persistent configuration (avoid manual copy-paste of thresholds)
- Error handling (device disconnect recovery)

---

### Presentation Materials (Weeks 10-12)
**Lead**: Anya Goel, Ann Chang

- **Week 10**: Design conference poster (A2 format, print at Officeworks)
- **Week 11**: Demo video (2-3 minutes, show full cooking session)
- **Week 12**: Final stand-up presentation slides

---

### Ethical Analysis (Week 9-10)
**Lead**: Sammy Bugata, Ann Chang

- Draft ethical considerations document using Ethicsfordesigners.com framework
- Address: Privacy (camera/audio monitoring), accessibility (color blindness, language barriers), misuse potential (surveillance normalization)
- Consultation: Run by UQ Human Research Ethics for informal feedback

---

## Blockers / Issues

### Technical Challenges

1. **Camera Calibration Instability**  
   - Zone boundaries invalid if camera moved/rotated between sessions
   - **Workaround**: Added `--set-size` flag to rescale zones to target resolution
   - **Long-term**: Normalize coordinates (0.0-1.0 relative) instead of absolute pixels

2. **Audio Threshold Environment-Dependent**  
   - Must recalibrate for each demo location (room acoustics vary)
   - **Workaround**: Run calibration tool 30 minutes before each demo
   - **Long-term**: Adaptive noise cancellation

3. **Serial Port Platform Inconsistency**  
   - macOS: `/dev/tty.usbserial-*`, Windows: `COM3`/`COM4`, Linux: `/dev/ttyUSB0`
   - **Current**: Hardcoded for macOS
   - **Planned**: Auto-detection using `pyserial.tools.list_ports` (Week 10)

### Team Coordination

4. **Git Workflow Issues**  
   - Multiple force pushes overwrote refactoring attempts (Week 5 config externalization)
   - **Fix**: Branch protection enabled on main (Week 9 onward)
   - **Lesson**: Should have locked main branch earlier

5. **Code Documentation Inconsistency**  
   - Some modules well-documented (calibration tools), others sparse (main script)
   - **Action**: Dedicate 2 hours Week 10 for docstring cleanup

### Resource Constraints

6. **User Recruitment Challenges**  
   - Difficulty finding 5 available international students during exam period
   - **Solution**: Offer $20 Coles gift card incentive per participant
   - **Backup**: Use housemates of team members if recruitment falls short (acknowledge bias in report)

---

## Decisions Made

### Feature Prioritization (Week 8 Team Meeting)

**IN SCOPE for Week 12 demo**:
-  Core functionality: Task rotation + tool tracking + noise monitoring
-  Calibration tools (must work on demo day)
-  Visual feedback (LED states)

**OUT OF SCOPE**:
-  Mobile app (originally planned for personal progress tracking)
-  Multi-camera support (single camera sufficient for demo table)
-  Cloud sync (local processing only, privacy-preserving)

**Rationale**: Focus on robust core experience rather than feature breadth. Demo should showcase **one complete cooking session** without technical failures.

---

### Technology Stack Finalized (Week 4)

**Selected**:
- Python (rapid prototyping, rich library ecosystem)
- OpenCV (ArUco detection mature and well-documented)
- Arduino (team member has prior experience, low risk)

**Rejected**:
- Raspberry Pi (overkill for LED control, adds complexity)
- TensorFlow object detection (too slow for real-time, ArUco sufficient)
- Cloud APIs (privacy concerns, internet dependency)

---

### Ethical Boundary (Week 6)

**Decision**: System will **not record video or audio**, only process in real-time.  
**Rationale**: Minimize privacy risks. Frame-by-frame processing + amplitude thresholds sufficient for functionality without surveillance concerns.

---

## Next Milestones

### Week 10 (Oct 21-25)
- [ ] Complete user testing with 5 participants
- [ ] Analyze testing data (quantitative metrics + qualitative feedback)
- [ ] Implement 3 priority fixes (timer extension, audio recalibration, marker guide)
- [ ] Draft conference poster content

### Week 11 (Oct 28-Nov 1)
- [ ] Finalize poster design + print at Officeworks
- [ ] Record demo video (2-3 minutes)
- [ ] Cross-platform testing (borrow Windows laptop for serial port testing)
- [ ] Complete ethical considerations document

### Week 12 (Nov 4-8)
- [ ] Final stand-up presentation (15 minutes)
- [ ] Working demo at showcase
- [ ] Submit all course materials
- [ ] Individual reports

---

## Prototype Preview

**Current State**: Low-fidelity but functional

![Prototype Setup](prototype-week9.jpg)  
*Figure: Hardware setup for Week 9 demo (Arduino + LED strip + camera + mic)*

**Demo Plan for Today**:
1. Show task rotation timer (60s countdown → blue blink → rotation)
2. Demonstrate tool tracking (move knife outside TABLE zone → yellow blink)
3. Simulate noise violation (loud clap → red blink + voice prompt)

**Expected Questions**:
- Q: How do you handle camera calibration if table moves?
- A: We have a calibration tool that takes ~2 minutes to redraw zones.

- Q: What if users ignore the LED prompts?
- A: System can't physically enforce, relies on social contract. Future: add progress tracking to incentivize compliance.

- Q: Privacy concerns with camera monitoring?
- A: No recording, only real-time processing. We've drafted ethical considerations addressing this (see Wiki).

---

## Reflection

### What's Going Well
-  Strong user research foundation (5 interviews provided clear problem definition)
-  Iterative design approach (3 versions, each addressing prior feedback)
-  Technical feasibility validated (core functionality working by Week 8)

### What We'd Do Differently
-  Start Git workflow discipline earlier (branch protection from Week 1)
-  Prototype hardware earlier (waited until Week 4, could have done Week 2)
-  Budget more time for calibration tool development (took longer than expected)

### Key Learning
**Technology doesn't solve social problems—it provides structure for humans to solve them together.** Our system only works if users **want** to collaborate; it can't force cooperation. This realization shifted our design from "enforcing fairness" to "making fairness visible and easy."

---

*Next presentation: Week 12 final demo (Nov 5)*