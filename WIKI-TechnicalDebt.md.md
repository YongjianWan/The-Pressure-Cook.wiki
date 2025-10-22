# Technical Debt

> **Navigation**: [Home](WIKI.md) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

---

## Overview

This page documents **known issues** and **attempted fixes** that were not implemented due to time constraints or rejected during code review.

---

## Critical Issues (Showstoppers)

### 1. Platform-Specific Serial Paths

**Problem**: Serial port hardcoded to macOS path `/dev/tty.usbserial-*`

**Impact**:
- Windows users: Must manually find `COM3`, `COM4`, etc. and edit line 47
- Linux users: Must find `/dev/ttyUSB0`, `/dev/ttyACM0`, etc.
- No error message if port not found (program crashes)

**Attempted Fix (Week 5)**:
```python
# Proposed: Auto-detect Arduino serial port
import serial.tools.list_ports

def find_arduino():
    ports = serial.tools.list_ports.comports()
    for port in ports:
        if 'Arduino' in port.description or 'USB' in port.description:
            return port.device
    return None

arduino_port = find_arduino()
if arduino_port:
    ser = serial.Serial(arduino_port, 9600)
else:
    print("Arduino not found. Please connect and restart.")
    sys.exit(1)
```

**Status**: Not merged  
**Rejection Reason**: "Mac setup works, don't break it before demo"  
**Decision Date**: Oct 15 (1 week before demo)

**Estimated Fix Time**: 2 hours  
**Risk**: Low (pyserial.tools.list_ports is stable)

---

### 2. Configuration Not Persistent

**Problem**: Audio thresholds must be manually copied from calibration output into code

**Impact**:
- Every recalibration requires editing source code
- High risk of copy-paste errors (wrong sign, decimal point)
- No validation if thresholds make sense (e.g., release > trigger)

**Attempted Fix (Week 5)**:
```python
# Proposed: Save/load from config/audio.json

# In sound-calibrate.py (save calibration)
import json
config = {
    "trigger_db": p95 + 6,
    "release_db": p95 + 2,
    "calibrated_at": datetime.now().isoformat(),
    "room": "Demo Hall A"
}
with open("config/audio.json", "w") as f:
    json.dump(config, f, indent=2)

# In main script (load calibration)
try:
    with open("config/audio.json") as f:
        cfg = json.load(f)
        TRIGGER_DB = cfg["trigger_db"]
        RELEASE_DB = cfg["release_db"]
        print(f"Loaded calibration from {cfg['calibrated_at']}")
except FileNotFoundError:
    print("WARNING: Using default thresholds. Run sound-calibrate.py first.")
    TRIGGER_DB = -30.0  # Default fallback
    RELEASE_DB = -34.0
```

**Status**: Partially implemented, then reverted  
**Rejection Reason**: "Too many moving parts for demo day"  
**Decision Date**: Oct 17 (5 days before demo)

**Estimated Fix Time**: 4 hours (implementation + testing)  
**Risk**: Medium (file I/O errors, JSON parsing)

---

### 3. No Error Recovery

**Problem**: Device disconnect causes program crash (no exception handling)

**Impact**:
- Camera unplug → `cv2.VideoCapture.read()` returns False → unhandled
- Microphone unplug → `sounddevice` callback exception → crash
- Arduino unplug → `serial.Serial.write()` exception → crash

**Attempted Fix (Week 6)**:
```python
# Proposed: Graceful degradation

# Camera disconnect
ret, frame = cap.read()
if not ret:
    print("Camera lost, attempting reconnect...")
    cap.release()
    cap = cv2.VideoCapture(0)
    if not cap.isOpened():
        # Fall back to audio-only mode
        vision_enabled = False
        ser.write(b'OFF\n')  # Turn off camera-dependent LED states

# Arduino disconnect
try:
    ser.write(b'DEFAULT_GREEN\n')
except serial.SerialException:
    print("Arduino disconnected, attempting reconnect...")
    try:
        ser.close()
        ser = serial.Serial(find_arduino(), 9600)
    except Exception as e:
        print(f"Reconnect failed: {e}. Running in monitoring mode only.")
        arduino_enabled = False
```

**Status**: Not implemented  
**Reason**: "Focus on preventing disconnects, not handling them"  
**Decision Date**: Oct 10

**Estimated Fix Time**: 8 hours (exception handling + reconnection logic + testing)  
**Risk**: High (state synchronization during reconnect)

---

## Major Issues (Usability Problems)

### 4. Multiple Configuration File Copies

**Problem**: `zones.json` exists in 5+ locations with different coordinates

**Locations**:
```
config/zones.json              ← Intended location
zones.json                     ← Root directory (sometimes used)
code-archive/1510_merged_code_simulation/config/zones.json
code-archive/anya_sammy work/phone-camera/.../config/zones.json
code-archive/mac/zones.json
```

**Impact**:
- Main script may load wrong file if path hardcoded incorrectly
- Confusion which file to edit after recalibration
- Git conflicts when multiple versions committed

**Attempted Fix (Week 7)**:
```python
# Proposed: Enforce single config location with fallback

import os

CONFIG_PATH = "config/zones.json"

if not os.path.exists(CONFIG_PATH):
    print(f"ERROR: {CONFIG_PATH} not found.")
    print("Run camera_calibrator.py to create zones, or check working directory.")
    sys.exit(1)

with open(CONFIG_PATH) as f:
    zones = json.load(f)
```

**Status**: Partially implemented (hard error if missing)  
**Remaining Issue**: Old copies not deleted from repo

**Estimated Fix Time**: 1 hour (cleanup + documentation)

---

### 5. Camera Resolution Mismatch

**Problem**: Zone calibration invalid if camera resolution changes

**Scenario**:
1. Calibrate with MacBook 1280x720 camera → save zones
2. Switch to USB 1920x1080 camera for demo
3. Zone coordinates off by 1.5x scale factor → false triggers

**Impact**:
- Markers incorrectly detected as out of zone
- Polygons don't match physical layout
- Must recalibrate from scratch

**Attempted Fix (Week 4)**:
```python
# Proposed: Normalize coordinates + runtime scaling

# Save as normalized 0.0-1.0 coordinates
def save_zones_normalized(zones, frame_w, frame_h):
    normalized = []
    for zone in zones:
        pts_norm = [(x/frame_w, y/frame_h) for x, y in zone["pts"]]
        normalized.append({"name": zone["name"], "pts": pts_norm})
    return {
        "reference_size": {"width": frame_w, "height": frame_h},
        "zones": normalized
    }

# Load and scale to actual camera resolution
def load_zones_scaled(cfg, actual_w, actual_h):
    zones = []
    for zone in cfg["zones"]:
        pts_scaled = [(int(x * actual_w), int(y * actual_h)) for x, y in zone["pts"]]
        zones.append({"name": zone["name"], "pts": pts_scaled})
    return zones
```

**Status**: Not implemented  
**Rejection Reason**: "Simpler to just recalibrate"  
**Decision Date**: Sep 28

**Estimated Fix Time**: 6 hours (refactor coordinate storage + update calibrator)  
**Risk**: Medium (floating-point precision issues at high resolution)

---

### 6. No Logging System

**Problem**: Debug output mixed with user-facing messages

**Current Output** (example):
```
Room dB: -42.3
[DEBUG] Marker 10 detected at (450, 230)
Camera lost, retrying...
[DEBUG] Serial write: DEFAULT_GREEN
Task rotation in 5 seconds
[DEBUG] Audio callback: RMS=0.023, dB=-32.8
Please keep it down!
```

**Impact**:
- Hard to distinguish errors from normal operation
- No log file for post-demo debugging
- Verbose output slows down terminal rendering

**Proposed Fix**:
```python
import logging

# Setup
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(message)s',
    handlers=[
        logging.FileHandler("stirwars.log"),
        logging.StreamHandler()  # Still print to console
    ]
)

# Usage
logging.info("System ready")
logging.debug(f"Marker {id} at ({x}, {y})")
logging.warning("Camera lost, retrying...")
logging.error(f"Serial exception: {e}")
```

**Status**: Not implemented  
**Reason**: "Time better spent on core features"

**Estimated Fix Time**: 3 hours (replace all `print()` statements)  
**Risk**: Low

---

## Minor Issues (Polish)

### 7. Magic Numbers Throughout Code

**Problem**: Thresholds, delays, colors hardcoded without explanation

**Examples**:
```python
# Line 47: Serial port (should be constant or config)
ser = serial.Serial('/dev/tty.usbserial-140', 9600)

# Line 89-91: Audio thresholds (should be config)
TRIGGER_DB = -32.1
RELEASE_DB = -36.1

# Line 123: Timer duration (should be parameter)
if elapsed_time > 60:  # Why 60? Should be TASK_ROTATION_INTERVAL

# Line 156: Camera index (should be auto-detected or config)
cap = cv2.VideoCapture(0)

# Arduino line 3: LED count (should be #define or runtime config)
#define NUMPIXELS 30

# Arduino line 4: Pin (should be configurable)
#define PIN 6
```

**Proposed Fix**:
```python
# config.py (central configuration)
class Config:
    # Serial
    SERIAL_PORT = "auto"  # or "/dev/tty.usbserial-*"
    SERIAL_BAUD = 9600
    
    # Audio
    AUDIO_DEVICE = 2
    AUDIO_SAMPLE_RATE = 44100
    TRIGGER_DB = -32.1  # Load from audio.json if exists
    RELEASE_DB = -36.1
    
    # Camera
    CAMERA_INDEX = 0
    CAMERA_WIDTH = 1920
    CAMERA_HEIGHT = 1080
    ZONES_PATH = "config/zones.json"
    
    # Timing
    TASK_ROTATION_SECONDS = 60
    MARKER_MISSING_TIMEOUT = 5.0
    MESSY_TRIGGER_DELAY = 1.0
```

**Status**: Not implemented  
**Estimated Fix Time**: 4 hours (refactor + test)

---

### 8. Inconsistent Naming Conventions

**Problem**: Mixed styles throughout codebase

**Examples**:
```python
# Python: Inconsistent
TRIGGER_DB       # UPPER_CASE constant
ledState         # camelCase variable
marker_detected  # snake_case variable
def handleSerial # camelCase function
def send_command # snake_case function

# Arduino: Consistent (good)
enum State       # PascalCase enum
ledState         # camelCase variable
fillColor()      # camelCase function
```

**Recommendation**: Follow PEP 8 (Python style guide)
- Constants: `UPPER_CASE`
- Variables/functions: `snake_case`
- Classes: `PascalCase`

**Status**: Cleanup deferred

---

### 9. Commented-Out Debug Code

**Problem**: Dead code left in repository

**Example** (line 178):
```python
# print(f"DEBUG: Marker {id} at ({x}, {y})")  # Old debug
# print(f"Zone: {zone_name}, Inside: {inside}")  # Remove after testing
# cv2.imshow("Debug", frame)  # Comment out for production
```

**Impact**: Cluttered code, confusing for new developers

**Fix**: Remove all commented debug code before final commit

**Status**: Not cleaned up (demo priority)

---

### 10. No Unit Tests

**Problem**: No automated testing for core functions

**Untested Components**:
- Audio RMS calculation
- ArUco marker detection
- Zone boundary checking (point-in-polygon)
- Serial command formatting
- Timer logic

**Proposed Test Structure**:
```python
# tests/test_audio.py
import unittest
from sound_calibrate import hp1, block_db

class TestAudio(unittest.TestCase):
    def test_highpass_filter(self):
        # Test 100 Hz sine wave is attenuated
        signal = generate_sine(100, 1.0, 44100)
        filtered = hp1(signal, 44100, fc=100)
        self.assertLess(rms(filtered), rms(signal) * 0.5)
    
    def test_block_db_calculation(self):
        # Test known amplitude → dB conversion
        buf = np.array([0.5] * 1024)
        db = block_db(buf)
        self.assertAlmostEqual(db, -6.02, places=1)  # 20*log10(0.5) ≈ -6 dB

# tests/test_vision.py
import unittest
from camera import point_in_polygon

class TestVision(unittest.TestCase):
    def test_point_inside_square(self):
        polygon = [(0, 0), (10, 0), (10, 10), (0, 10)]
        self.assertTrue(point_in_polygon((5, 5), polygon))
    
    def test_point_outside_square(self):
        polygon = [(0, 0), (10, 0), (10, 10), (0, 10)]
        self.assertFalse(point_in_polygon((15, 5), polygon))
```

**Status**: Not implemented (time constraints)  
**Estimated Time**: 12 hours (test suite setup + coverage)

---

## Attempted Git Workflow Improvements

### Branch Protection Proposal (Week 3)

**Proposed Rules**:
```yaml
# .github/branch-protection.yml (if using GitHub)
branches:
  main:
    protection:
      required_pull_request_reviews:
        required_approving_review_count: 1
      required_status_checks:
        - lint
        - test
      enforce_admins: true
      restrictions:
        users: []
        teams: []
```

**Status**: Proposed, enabled briefly, then disabled  
**Reason**: "Too slow for rapid iteration"  
**Impact**: Multiple force pushes overwrote improvements

---

### Pre-Commit Hooks Proposal (Week 4)

**Proposed** (`.git/hooks/pre-commit`):
```bash
#!/bin/bash
# Prevent committing debug files

if git diff --cached --name-only | grep -E '(__pycache__|\.pyc|\.DS_Store|zones\.json)'; then
    echo "ERROR: Attempting to commit debug/config files"
    echo "Please remove these from staging area"
    exit 1
fi

# Run linter
pylint $(git diff --cached --name-only --diff-filter=ACM | grep '\.py$')
if [ $? -ne 0 ]; then
    echo "ERROR: Linting failed"
    exit 1
fi
```

**Status**: Not adopted  
**Reason**: "Adds friction to commits"

---

## Prioritization for Future Work

### If Refactoring (1-2 Weeks)

**Phase 1: Stability** (Week 1)
1.  Implement serial port auto-detection
2.  Add exception handling for device disconnects
3.  Externalize all configuration to `config/`
4.  Add logging system

**Phase 2: Cross-Platform** (Week 2)
5.  Test on Windows, fix serial paths
6.  Test on Linux, fix camera backends
7.  Add platform detection and adapt automatically
8.  Update documentation with platform-specific notes

**Phase 3: Polish** (If Time)
9. Normalize zone coordinates
10. Add unit tests
11. Clean up magic numbers
12. Remove dead code

### If Production Deployment (1-2 Months)

**Must-Have**:
- Web interface for calibration (no code editing)
- Database for configuration history
- Multi-camera support
- Health monitoring dashboard
- Automated testing CI/CD

**Estimated Effort**: 1 developer, 6-8 weeks

---

## Summary: Known Issues by Severity

| Severity | Count | Examples |
|----------|-------|----------|
| **Critical** | 3 | Platform-specific paths, no config persistence, no error recovery |
| **Major** | 3 | Multiple config copies, resolution mismatch, no logging |
| **Minor** | 4 | Magic numbers, naming inconsistency, debug code, no tests |

**Total Technical Debt**: ~60 hours to address all issues  
**Demo Impact**: Mitigated by controlled demo environment (macOS, pre-calibrated)

---

*[Back to Home](WIKI.md)*