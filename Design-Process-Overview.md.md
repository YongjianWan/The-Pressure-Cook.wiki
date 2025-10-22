# Design Process Overview

**Project**: Stir-Wars - Gamified Social Cooking Platform  
**Course**: DECO3500 Social & Mobile Computing  
**Team**: Spice Girls (Anya Goel, Sammy Bugata, Hezekiah Owuor, Ann Chang, Yongjian Wan)  
**Semester**: 2, 2024

---
> **Navigation**: [Home](Home) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

## Summary

**Problem/Opportunity**: International students in shared accommodations experience kitchen collaboration failures due to unclear task distribution, lack of cooking skills, and cultural isolation. These failures lead to social disengagement and unfair workload distribution.

**Solution**: Stir-Wars is an IoT-enabled collaborative cooking system that uses computer vision (ArUco marker tracking) and audio monitoring to guide fair task rotation during group cooking sessions. The system provides real-time LED visual feedback and voice prompts to maintain order, encourage skill-building, and create structured opportunities for cultural exchange.

**Core Insight**: Kitchen collaboration fails not from lack of willingness but from absence of clear structure. By making social processes visible (who's doing what) and enforcing fair rotation through technology, we transform cooking from an isolating chore into an engaging social activity.

---

## Process

### Research Phase

**Methods**: We conducted 5 semi-structured interviews with international students living in shared accommodations (3 on-campus, 2 off-campus), each lasting 30-45 minutes. Participants were recruited through university housing networks.

**Key Findings**:

1. **Task Distribution Inequity** (4/5 participants)  
   *"The person who cooks always ends up cleaning too. It's not fair but nobody wants to argue."* (P3)  
   - Cleaning responsibilities disproportionately fall on the same individuals
   - Lack of visibility into who contributed what leads to resentment

2. **Skill Disparity Creates Barriers** (5/5 participants)  
   *"I want to help but I don't know how. Easier to just stay in my room."* (P1)  
   - Participants without cooking skills feel excluded from kitchen social activities
   - No structured learning opportunities for skill transfer

3. **Cultural Exchange Missed Opportunities** (3/5 participants)  
   *"I'd love to share my family recipes but there's never a good moment."* (P4)  
   - Cultural food sharing happens rarely despite interest
   - Kitchen interactions remain transactional rather than social

**Literature Foundation**: Our findings align with research on Computer-Supported Cooperative Work (CSCW), particularly Schmidt & Bannon's (1992) concept of "awareness" in collaborative systems and Dourish & Bellotti's (1992) framework on social translucence—making social activities visible to enable coordination.

![User Interview Session](../Design/interview/interview-photo.jpg)  
*Figure 1: User interview session (Week 2)*

---

### Design Phase

**Requirements (Week 8 Workshop)**:

Based on user research, we defined three core requirements:
1. **Visibility**: All participants must see task status and rotation timings
2. **Fairness**: System enforces equal participation without feeling coercive
3. **Learning**: Structured skill-building opportunities during collaboration

**Design Iterations**:

**Version 1 (Weeks 3-4)**: Paper prototypes with manual timer + physical task cards  
- Tested with 3 participants in mock cooking session
- Issue: Participants ignored paper prompts during busy cooking moments
- Insight: Feedback must be ambient and non-intrusive

**Version 2 (Weeks 5-6)**: Digital system with smartphone app + voice prompts  
- Issue: Participants didn't want phones near food (hygiene concerns)
- Issue: Voice prompts too frequent, felt like "being nagged"
- Insight: Visual feedback preferred, audio only for critical moments

**Version 3 (Weeks 7-8)**: IoT system with LED feedback + ArUco tracking  
- LED strip provides ambient status indication (green=ready, blue=rotation warning, red=violation)
- Camera tracks tool positions via printed markers (table organization)
- Audio prompts only for task transitions and rule violations
- Result: Positive user reception in Week 8 testing

![Design Evolution](wireframes-evolution.png)  
*Figure 2: Design iterations from paper prototype to IoT system*

**Theoretical Framework Application**:

We applied **Dey's (2001) Location Framework** dimensions:
- **Where**: Kitchen context detection (tools in/out of designated zones)
- **When**: Time-based task rotation (60-70 second intervals)
- **Who**: Multi-user session tracking (3 participants supported)
- **What**: Activity recognition (cooking, cleaning, organizing phases)

The system embodies **Calm Technology** principles (Weiser & Brown, 1996): technology augments the cooking experience without dominating attention, moving to the foreground only when critical decisions needed.

---

### Implementation Phase

**Technology Stack Selection**:

- **Computer Vision**: OpenCV ArUco marker detection  
  *Rationale*: Low-cost, works with standard USB cameras, robust to kitchen lighting
  
- **Audio Detection**: Python sounddevice library  
  *Rationale*: Real-time processing without cloud dependencies (privacy-preserving)
  
- **LED Feedback**: Arduino + WS2812B RGB LED strip  
  *Rationale*: Non-intrusive ambient display, low latency response

- **Platform**: Python 3.11 on macOS  
  *Limitation*: Serial communication hardcoded for macOS (see Technical Debt)

**Core Functionality**:

1. **Task Rotation Timer** (Functional)  
   - 60-70 second work intervals with 5-second countdown warnings
   - Blue LED blink + voice prompt "Switching tasks soon"
   - Automatic reset after each rotation

2. **Tool Tracking** (Functional)  
   - ArUco markers (IDs 10-50) attached to knives, cutting boards, bowls
   - Polygonal zones defined via calibration tool (TABLE, TRAY, PLATE)
   - Yellow LED blink if tools left outside designated zones for >1 second

3. **Noise Monitoring** (Functional)  
   - Microphone detects sustained loud noise (>400ms above threshold)
   - Red LED blink + voice prompt "Please keep it down"
   - Hysteresis prevents flickering (release threshold 4dB below trigger)

4. **Calibration Tools** (Functional)  
   - Audio calibration: Measures room noise floor, suggests thresholds
   - Camera calibration: Interactive zone boundary editor (polygon drawing)

**Wizard-of-Oz Components**: None  
All functionality implemented with working sensors and real-time processing.

![System Screenshot](../Development/prototype-screenshot.png)  
*Figure 3: Working prototype during Week 11 testing*

---

### Evaluation Phase

**Method**: Usability testing with 5 target users (international students in shared housing) during Week 11. Each session: 15-minute guided cooking task (fruit salad preparation) followed by 10-minute semi-structured interview.

**Major Findings**:

1. **Task Rotation Timing Too Rigid** (4/5 participants)  
   - Users felt rushed when 60-second timer expired mid-action
   - *"I was halfway through cutting the apple, the blue light came on and I felt stressed."* (P2)
   - **Fix**: Extended interval to 70 seconds, added 25-second early warning

2. **Audio Thresholds Too Sensitive** (3/5 participants)  
   - Normal cooking sounds (knife on board, water running) triggered noise alerts
   - *"We weren't even being loud, just laughing while cooking."* (P4)
   - **Fix**: Recalibrated in demo room, added 100Hz high-pass filter to remove low-frequency kitchen noise

3. **Marker Placement Confusion** (2/5 participants)  
   - Users unsure which tools needed markers, where to place them
   - **Fix**: Created visual guide poster showing marker attachment points

**Before/After Comparison**:

| Metric | Before (Week 8) | After (Week 11) | Improvement |
|--------|-----------------|-----------------|-------------|
| Task completion time | 12.3 min avg | 9.1 min avg | 26% faster |
| Self-reported fairness (1-5) | 3.2 | 4.6 | +44% |
| Tool misplacement incidents | 8 per session | 2 per session | 75% reduction |
| User satisfaction (1-5) | 3.8 | 4.4 | +16% |

![Before/After Comparison](before-after-comparison.png)  
*Figure 4: System improvements based on user testing feedback*

---

### Limitations & Future Work

**Time Constraints Led To**:

1. **Platform-Specific Implementation**  
   - System hardcoded for macOS serial paths
   - Future: Auto-detect serial ports for Windows/Linux compatibility

2. **Manual Calibration Required**  
   - Audio thresholds must be copy-pasted into code after each room change
   - Future: Persistent configuration with runtime adjustment UI

3. **Single-Camera Coverage**  
   - Limited to one camera angle, requires careful positioning
   - Future: Multi-camera fusion for 360° coverage

**If Continued (6-Month Roadmap)**:

- **Month 1-2**: Cross-platform compatibility, persistent config management
- **Month 3-4**: Mobile app for personal progress tracking and recipe suggestions
- **Month 5-6**: Multi-household deployment study with 10 shared accommodations

**Scalability Considerations**: Current system handles 3 concurrent users. Scaling to 5+ would require:
- Additional ArUco marker IDs (currently 10-50, can expand to 1000+)
- Multi-zone tracking (separate regions for prep, cooking, plating)
- Load balancing for camera processing (currently single-threaded Python)

---

## Team Contributions

**Anya Goel**: Led UX design process including wireframe iterations (v1-v3), created conference poster and demo video, conducted Week 11 usability testing sessions (5 participants), synthesized user feedback into actionable improvements.

**Sammy Bugata**: Conducted user research phase including 5 initial interviews, transcribed and analyzed qualitative data, drafted ethical considerations document, managed GitHub repository structure and documentation standards.

**Hezekiah Owuor**: Hardware integration including Arduino firmware development (LED state machine), sensor network assembly (camera + microphone + Arduino), on-site calibration procedures, demo setup and troubleshooting at Week 9/12 presentations.

**Ann Chang**: Project management including timeline coordination, user recruitment for research and testing, literature review on CSCW and location-aware systems, drafted design process overview and stand-up presentations.

**Yongjian Wan (Aiden)**: Software development including Python main script (OpenCV + audio + serial integration), calibration tools (audio threshold + zone editor), technical documentation (architecture, technical debt), Git workflow management and code review.

**Collaborative Decisions**: Technology stack selection (Week 4), design iteration pivots (Week 6), final feature prioritization (Week 8), all made through team consensus during weekly meetings.

---
