> # Stand-up Presentation - Week 8

---
> **Navigation**: [Home](Home) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

# Stand-up - Week 8

**Date:** September 30, 2024  
**Attendees:** Anya Goel, Sammy Bugata, Hezekiah Owuor, Ann Chang, Yongjian Wan + Tutor

---

## What we did (since project start)

**Ann Chang (PM + Research Lead):**
- Conducted 5 user interviews with international students in shared housing
- Literature review: 8 papers on CSCW, context-aware computing, social translucence
- Synthesized findings into 4 core pain points (cleaning inequity, skill barriers, autonomy vs. collaboration, cultural isolation)

**Anya Goel (UX Designer):**
- Created 3 design iterations:
  - v1: Mandatory rotation app (rejected - too controlling)
  - v2: Gamified mobile app (rejected - hygiene concerns)
  - v3: IoT kitchen stations (selected - hands-free, ambient feedback)
- Designed 5-station physical layout with cardboard mockup (1:5 scale)
- Drew station interaction mockups (poster board + markers)

**Sammy Bugata (UX Researcher):**
- Paper prototype materials: character cards, task sequence cards, event cards, token system
- Tested paper prototype with 3 participants (role-play cooking scenario)
- Documented usability issues: rotation timing too fast, noise lockdown too harsh, token economy confusing

**Hezekiah Owuor (Tech Lead):**
- Researched sensor options for 5 stations
- Confirmed hardware inventory: Raspberry Pi 3B+, OV5647 camera, 16-sensor kit
- Mapped sensor-to-station assignments (motion, vibration, moisture, sound, light)

**Yongjian Wan (Backend Developer):**
- Set up Github repo structure
- Drafted technical architecture (Python + Flask + Socket.io + OpenCV)
- Created preliminary system requirements doc

---

## What we'll do (next 2 weeks)

**Week 9 (Stand-up Presentation):**
- **All members:** Rehearse paper prototype demo (3-person role-play)
- **Ann:** Write presentation script, explain design decisions
- **Anya:** Print enlarged station diagrams, prepare visual aids
- **Sammy:** Document ethical considerations (sensor privacy, data handling)

**Week 10-11 (Technical Implementation Sprint):**
- **Hezekiah:** 
  - Day 1-2: Single sensor proof-of-concept (sound detection → LED response)
  - Day 3-4: Multi-sensor integration (5 stations networked)
  - Day 5: Camera activity monitoring baseline
- **Yongjian:** 
  - Flask web server setup
  - Socket.io real-time communication between devices
  - Local database for session tracking
- **Anya:** High-fidelity UI mockups for web interface (mobile-first)
- **Sammy:** User testing plan (recruit 5 participants, draft protocol)

---

## Blockers / Issues

**1. Sensor Reliability Uncertainty**
- No team member has prior experience with Raspberry Pi GPIO programming
- Unknown: Can we actually get 5 sensors working simultaneously without interference?
- **Risk mitigation:** Start with 1-2 sensors in Week 10, expand gradually

**2. Real-time Multi-user Sync Complexity**
- Socket.io for 3+ concurrent users - none of us have done this before
- Potential lag/desync issues
- **Fallback plan:** Single-device demo with simulated multi-user (localStorage)

**3. Camera Detection Accuracy**
- OpenCV on Raspberry Pi 3B+ performance unknown (target: 5-8 FPS)
- Lighting conditions in demo venue unpredictable
- **Backup:** Manual trigger buttons if computer vision fails

**4. Timeline Pressure**
- Other courses have midterms Week 10-11
- Hardware integration might take longer than 2 weeks
- **Buffer:** Prioritize P0 features (timer rotation), defer P2 (camera tracking)

---

## Decisions Made

**Design Decisions:**
- **Chose IoT over mobile app** (Rationale: hygiene, ambient awareness, shared physicality)
- **5-station layout** over 3-station (more task variety, better workload distribution)
- **Rule-based conflict resolution** over AI/manual arbitration (predictable fairness)
- **Non-competitive point system** (no leaderboard, points unlock features instead)

**Technical Stack:**
- **Hardware:** Raspberry Pi 3B+ (already owned), Arduino Uno (LED control), 16-sensor kit
- **Backend:** Python 3.11 + Flask + Socket.io
- **Frontend:** Progressive Web App (React or vanilla JS TBD)
- **Computer Vision:** OpenCV + ArUco markers (privacy-friendly, no recording)

**Scope for Week 12 Demo:**
- **IN:** Task rotation timer, noise detection, LED feedback, 3-person cooking session
- **OUT:** Recipe suggestions, mobile app, progress tracking, cross-household leaderboard
- **Rationale:** Robust core experience beats feature breadth

**Ethical Boundaries:**
- **No video/audio recording** (only real-time processing)
- **No persistent user tracking** (session data deleted after demo)

---

## Next Milestone

**Week 9 (Oct 7):** 
- Deliver 15-min stand-up presentation with paper prototype demo
- Get tutor feedback on sensor approach + feasibility
- Finalize hardware procurement (check for any missing components)

**Week 10 (Oct 14):**
- Have at least 1 working sensor → LED feedback loop
- Web interface accessible on 3 devices (even if data is fake)
- Decide: continue with full 5-station system or simplify to 3-station

**Week 12 (Oct 28):**
- Live demo with 3 participants cooking fruit salad
- Backup: Pre-recorded video + wizard-of-oz simulation if hardware fails

---

## Notes

**Confidence level for Week 12 demo:**
- Core functionality (timer + rotation): **High** (straightforward)
- Sensor network (5 stations): **Medium** (complexity unknown)
- Camera tracking: **Low** (performance + calibration concerns)

**Realistic expectation:** 
- Best case: Full system working, impressive demo
- Likely case: 3 core features + manual overrides
- Worst case: Wizard-of-oz simulation + video walkthrough

**Key insight from paper prototype testing:**  
Users want **structure that enables spontaneity**, not rigid rules. The 60→70s rotation adjustment + optional cultural cards proved this - clear guidelines create confidence to experiment.

---