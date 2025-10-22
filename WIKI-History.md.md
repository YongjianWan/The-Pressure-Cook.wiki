# Development History

> **Navigation**: [Home](WIKI.md) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

---

## Version Timeline
```
Week 1-2   Week 3-4          Week 5-7              Week 8-9          Week 10-11
   │          │                 │                     │                 │
   ▼          ▼                 ▼                     ▼                 ▼
Sound      Camera          Integration          Refinement         Final Demo
Detection  Tracking        Attempts             + Testing          Oct 21-22
(v0.1)     (v0.2)          (v0.3-alpha)         (v0.3-beta)        (v0.3-final)
```

---

## Version 0.1: Standalone Audio Detection

**Timeline**: Weeks 1-2 (Early September)  
**Location**: `code-archive/Sound Detection/`

### Features
- Microphone amplitude monitoring
- Simple threshold detection
- Python script triggers system audio alarm

### Architecture
```
Microphone → Python (sounddevice) → System audio alarm
```

### Key Files
- `sound_detection/alarm.py` - Main detection loop
- `sound_detection/calibrate.py` - Threshold calibration tool
- `sound_detection/requirements.txt` - Dependencies

### Limitations
- No visual feedback
- No Arduino integration
- Single-threaded (blocking)

### Learning Outcomes
- Established audio processing pipeline (RMS → dBFS)
- Validated 100 Hz high-pass filter effectiveness
- Identified need for hysteresis (trigger/release thresholds)

---

## Version 0.2: Camera Tracking Prototype

**Timeline**: Weeks 3-4 (Mid-September)  
**Location**: `code-archive/1510_merged_code_simulation/`

### Features
- ArUco marker detection (DICT_4X4_50)
- Zone boundary calibration tool
- LED strip control via Arduino
- Marker generation utilities

### Architecture
```
Camera → Python (OpenCV ArUco) → Serial → Arduino → LED Strip
```

### Key Files
- `merged_code_cam.py` - Camera tracking main loop
- `roi_calibrator.py` - Zone boundary editor
- `make_aruco_duplex.py` - Generate printable markers
- `merged_code/merged_code.ino` - Arduino LED controller
- `config/zones.json` - Zone definitions

### New Components
- **ArUco markers**: IDs 10-50 generated and printed
- **Zone system**: TABLE, TRAY, PLATE polygons
- **LED feedback**: Color-coded state indication

### Issues Discovered
- Camera backend inconsistency (macOS vs. Windows)
- Zone JSON path confusion (multiple copies)
- No integration with audio module yet

---

## Version 0.3-alpha: First Integration Attempts

**Timeline**: Week 5 (Late September)  
**Locations**: 
- `code-archive/merging_microphoneV2/`
- `code-archive/anya_sammy work/merged_simulated code/`

### Goal
Merge audio detection + camera tracking into single script

### Approach 1: `merging_microphoneV2/`
**Author**: Primary development branch  
**Strategy**: Audio callback sets flags, main loop checks and sends serial commands

**Files**:
- `microphone_visual_mergev2.py` - Merged script
- `led_control/led_control.ino` - Updated Arduino firmware
- `calibrate.py` - Audio threshold tool

**Status**: Partially working, but serial communication unreliable

### Approach 2: `anya_sammy work/`
**Authors**: Parallel exploration by Anya & Sammy  
**Strategy**: Experimented with phone camera as alternative input

**Subdirectories**:
- `camera tracking/` - Standalone camera tests
- `merged_simulated code/` - Mock integration without hardware
- `phone-camera/` - Attempted iPhone camera via IP Webcam app
- `task switching/` - LED blink pattern tests

**Status**: Phone camera abandoned (latency issues), LED tests successful

### Integration Challenges
- **Timing conflicts**: Audio callback vs. camera frame capture
- **Serial buffer overflow**: Commands sent too frequently
- **State synchronization**: Python and Arduino state mismatch

---

## Version 0.3-beta: Stabilization

**Timeline**: Weeks 6-7 (Early October)  
**Location**: `code-archive/mac/`

### Focus
- Resolve serial communication issues
- macOS-specific optimizations
- Prepare for user testing

### Key Changes
- **Serial port discovery**: Added fallback logic for `/dev/tty.*` enumeration
- **Camera backend**: Forced `CAP_AVFOUNDATION` for macOS
- **LED timing**: Adjusted blink rates for visibility (200-400ms)
- **Zone validation**: Added timeout logic (clear state after 5s if marker lost)

### Files
- `camera.py` - Stabilized camera tracking
- `camera_works_fam.py` - Tested version with family members
- `run_hub.py` - Main script coordinator
- `ledstrip_countdown.py` - LED animation utilities

### User Testing (Week 7)
**Participants**: 3 international students in shared accommodations  
**Findings**:
- Audio threshold too sensitive in noisy environments
- Marker size too small (increased to 50mm)
- LED feedback not visible in bright lighting
- Task rotation timing too fast (increased to 60-70s)

**Documentation**: `Design/UserTesting Insights/Wk11 User Testing Analysis.docx`

---

## Version 0.3-final: Demo Build

**Timeline**: Weeks 8-9 (Mid-October)  
**Locations**: 
- `Development/final-working-code/` ✅
- `Development/final-with-timer-21oct/` (alternative)

### Production Branch: `final-working-code/`

**Main Script**: `no-quiet-only-loud-merged.py`  
**Features**:
- Merged audio + camera + serial
- Task rotation timer (60-70s)
- Multi-state LED control
- Calibration tools included

**Arduino Firmware**: `merged-arduino/merged-arduino.ino`  
**Changes**:
- Added `YELLOW_BLINK` state for marker out of zone
- Added `PINK_BLINK` reserved state
- Non-blocking state machine

**Calibration Tools**:
- `sound-calibrate.py` - Audio threshold calibration
- `camera_calibrator.py` - Zone boundary editor

**Configuration**:
- `config/zones.json` - Camera zone definitions (output from calibrator)

### Alternative Branch: `final-with-timer-21oct/`

**Main Script**: `time-up-merged.py`  
**Difference**: Adds on-screen countdown timer display  
**Status**: Not actively maintained (performance issues with timer rendering)

### Final Refinements (Oct 20-21)
- **Serial port path**: Hardcoded to `/dev/tty.usbserial-140` (specific Mac)
- **Audio thresholds**: Hardcoded post-calibration (no auto-load)
- **Camera index**: Changed from 1 to 0 (MacBook built-in)
- **Zone JSON path**: Changed from `zones.json` to `config/zones.json` (but inconsistent)

### Known Limitations Accepted for Demo
- ❌ Cross-platform compatibility
- ❌ Persistent configuration
- ❌ Error recovery
- ❌ Multi-camera support
- ❌ Runtime threshold adjustment

**Rationale**: "Demo stability over feature completeness"

---

## Git Workflow Issues

### Branch Strategy

**Proposed (Week 3)**:
```
main (protected)
├── dev
│   ├── feature/audio-detection
│   ├── feature/camera-tracking
│   └── feature/led-control
└── hotfix/serial-port-fix
```

**Actual**:
```
main (unprotected)
├── Direct commits
├── Force pushes
└── No pull requests
```

### Merge Conflicts

**Week 5: Config Externalization Attempt**
- **Commit**: Added `config/audio.json` auto-save
- **Result**: Overwritten by force push 3 days later
- **Lesson**: Branch protection should have been enforced

**Week 7: Serial Port Auto-Detection**
- **Commit**: Implemented `pyserial.tools.list_ports` discovery
- **Result**: Reverted with comment "Mac works, don't break it"
- **Lesson**: Cross-platform testing needed earlier

### File Management Problems

**`.gitignore` Issues**:
- OS-specific files committed (`__pycache__/`, `.DS_Store`)
- Config files with absolute paths committed
- Multiple `zones.json` copies in different directories
- Binary files (`.mp3`, `.m4a`) in `Design/interview/`

**Proposed `.gitignore` (Week 4, Not Adopted)**:
```
__pycache__/
*.pyc
.DS_Store
*.mp3
*.m4a
zones.json
config/audio.json
.venv/
```

---

## Lessons Learned

### What Worked Well
✅ **Modular development**: Audio and camera modules developed independently, then merged  
✅ **Calibration tools**: Separate utilities reduced main script complexity  
✅ **Arduino state machine**: Clean, non-blocking design proved reliable  
✅ **User testing**: Week 7 feedback improved threshold tuning

### What Didn't Work
❌ **No branch protection**: Force pushes overwrote improvements  
❌ **Config not externalized**: Manual copy-paste increased error risk  
❌ **Platform assumptions**: Mac-only paths blocked Windows/Linux users  
❌ **Parallel exploration**: Multiple `code-archive/` branches caused confusion

### Future Recommendations
1. **Lock main branch** on day 1
2. **Require pull requests** for all merges
3. **Externalize configuration** before first demo
4. **Test on all platforms** weekly (Mac/Windows/Linux)
5. **Document decisions** in commit messages (not just "fix")

---

## File Structure Evolution

### Week 1
```
Stir-Wars/
└── Sound Detection/
    └── sound_detection/
```

### Week 4
```
Stir-Wars/
├── Sound Detection/
└── 1510_merged_code_simulation/
```

### Week 7
```
Stir-Wars/
├── Sound Detection/
├── 1510_merged_code_simulation/
├── merging_microphoneV2/
├── anya_sammy work/
└── mac/
```

### Week 9 (Final)
```
Stir-Wars/
├── Development/
│   ├── final-working-code/      ← Active
│   ├── final-with-timer-21oct/
│   └── code-archive/            ← Historical
├── Design/
│   ├── interview/
│   └── UserTesting Insights/
└── config/
```

---

*[Next: Technical Debt →](WIKI-TechnicalDebt.md)*