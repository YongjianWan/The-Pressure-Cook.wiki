# Calibration Guide

> **Navigation**: [Home](WIKI.md) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

---

## Why Calibration Is Required

The system has **two environment-dependent thresholds**:

1. **Audio Trigger Threshold** (dBFS) - Varies by:
   - Room acoustics (size, materials)
   - Background noise (HVAC, traffic)
   - Microphone position and gain

2. **Camera Zone Boundaries** (pixels) - Varies by:
   - Camera position and angle
   - Lens focal length
   - Distance to cooking surface

**Design Decision**: Manual calibration with hardcoded results instead of runtime persistence.  
**Rationale**: "Simplicity for demo day" (see [Technical Debt](WIKI-TechnicalDebt.md))

---

## Audio Calibration

### Tool: `sound-calibrate.py`

**Purpose**: Measure room noise floor and suggest detection thresholds

### Usage
```bash
# List available audio devices
python sound-calibrate.py --help

# Calibrate for 20 seconds (default)
python sound-calibrate.py --in 2 --sr 44100 --seconds 20 --hp 100
```

**Parameters**:
- `--in`: Input device index (from device list)
- `--sr`: Sample rate in Hz (44100 for most USB mics)
- `--seconds`: Calibration duration (default: 20)
- `--hp`: High-pass filter cutoff in Hz (0 to disable)

### Process

1. **Capture audio** for specified duration
2. **Apply 100 Hz HPF** to remove low-frequency HVAC/floor vibration
3. **Compute RMS → dBFS** per block (1024 samples)
4. **Calculate statistics**:
   - Average dB (mean noise level)
   - 95th percentile (p95, loudest typical sounds)
5. **Suggest thresholds**:
   - **Trigger** = p95 + 6 dB (detect loud speech)
   - **Release** = p95 + 2 dB (4 dB hysteresis to prevent flicker)

### Example Output
```
Calibrating for 20s… talk at your normal level.

Room dB (HPF 100 Hz): avg=-42.3 dBFS, p95=-38.1 dBFS
Suggested thresholds:
  trigger ~ -32.1 dBFS
  release ~ -36.1 dBFS (4 dB below trigger)
```

### Applying Results (Manual Step)

**⚠️ Critical**: These values must be **manually copied** into main script.

**File**: `no-quiet-only-loud-merged.py`  
**Lines**: ~89-91
```python
# Example (update with your calibration values)
TRIGGER_DB = -32.1  # From calibration: p95 + 6
RELEASE_DB = -36.1  # From calibration: p95 + 2
```

### Why Manual Copy-Paste?

**Proposed Auto-Save (Week 5)**:
```python
# Save calibration to config/audio.json
with open("config/audio.json", "w") as f:
    json.dump({"trigger_db": trigger, "release_db": release}, f)

# Main script loads on startup
with open("config/audio.json") as f:
    cfg = json.load(f)
    TRIGGER_DB = cfg["trigger_db"]
```

**Status**: Not implemented  
**Reason**: "Avoid changing working code before demo"

---

## Camera Zone Calibration

### Tool: `camera_calibrator.py`

**Purpose**: Draw polygon boundaries around physical zones (TABLE, TRAY, PLATE)

### Usage
```bash
# Live camera mode (recommended)
python camera_calibrator.py --live --cam 0 --out config/zones.json

# Use existing photo
python camera_calibrator.py --img table_setup.jpg --out config/zones.json

# Force output to specific resolution (e.g., iPhone landscape)
python camera_calibrator.py --live --cam 0 --out config/zones.json --set-size 1920x1080
```

**Parameters**:
- `--live`: Use camera feed (press SPACE to pause and draw)
- `--img`: Calibrate on static image
- `--cam`: Camera index (default: 1, try 0 if fails)
- `--out`: Output JSON path (default: `config/zones.json`)
- `--set-size`: Force saved coordinates to specific resolution (WxH)

### Process

1. **Freeze frame** (SPACE in live mode) or load image
2. **Draw zones**:
   - **Left-click**: Add polygon point
   - **Right-click** or **Enter**: Finish current zone (system prompts for name)
   - **U**: Undo last point
   - **Z**: Undo last zone
3. **Save** (press 'S')
4. **Quit** (ESC)

### Zone Naming Convention

**Recommended names** (uppercase):
- `TABLE` - Main working surface (safety boundary)
- `TRAY` - Shared prep tray
- `PLATE` - Final assembly plate
- `TOOL_A`, `TOOL_B`, etc. - Individual tool parking spots

**Detection Logic**:
- Marker inside any allowed zone → OK
- Marker outside all zones for ≥1.0s → `MESSY_ON` (yellow blink)
- Marker missing from camera view for ≥0.5s → `HARD_OUT` (immediate red blink)

### Output Format

**File**: `config/zones.json`
```json
{
  "frame_size": {"width": 1920, "height": 1080},
  "zones": [
    {
      "name": "TABLE",
      "pts": [[100, 200], [400, 200], [400, 500], [100, 500]]
    },
    {
      "name": "TRAY",
      "pts": [[450, 250], [800, 250], [800, 480], [450, 480]]
    }
  ]
}
```

**Notes**:
- Polygon points stored as `[x, y]` pixel coordinates
- Coordinates **absolute** (not relative or normalized)
- If camera resolution changes, zones invalid (must recalibrate)

### macOS Camera Specifics

**Backend fallback** (line 33 in `camera_calibrator.py`):
```python
# Try CAP_ANY first, fall back to CAP_AVFOUNDATION for MacBook cameras
cap = cv2.VideoCapture(index, cv2.CAP_ANY)
if not cap.isOpened():
    cap = cv2.VideoCapture(index, cv2.CAP_AVFOUNDATION)  # macOS-specific
```

**Windows/Linux**: Replace `CAP_AVFOUNDATION` with `CAP_DSHOW` (Windows) or `CAP_V4L2` (Linux)

---

## Calibration Workflow Issues

### Audio Threshold Problems

**Issue**: Configuration not portable between environments  
**Impact**: Must recalibrate if:
- Demo moved to different room
- Microphone repositioned
- Background noise changes (HVAC on/off)

**Workaround**: Keep calibration notes for each demo location

**Proposed Fix (Not Implemented)**:
- Save thresholds to `config/audio.json`
- Main script loads on startup
- UI slider for runtime adjustment

---

### Camera Zone Problems

**Issue 1**: Multiple `zones.json` copies with conflicting coordinates
**Locations**:
- `config/zones.json` (intended path)
- `zones.json` (root directory, sometimes used by accident)
- `Development/code-archive/*/zones.json` (5+ outdated copies)

**Impact**: Main script may load wrong file if path hardcoded incorrectly

**Issue 2**: No resolution validation
**Scenario**:
1. Calibrate with MacBook 1280x720 camera
2. Switch to USB 1920x1080 camera for demo
3. Zone coordinates now off by 1.5x scale factor

**Workaround**: Use `--set-size` flag to pre-scale zones to target resolution

**Issue 3**: Absolute pixel coordinates not scalable
**Impact**: Swapping cameras with different aspect ratios breaks zones

**Proposed Fix (Week 4, Not Merged)**:
- Store zones as normalized coordinates (0.0-1.0)
- Scale to actual resolution at runtime
- Validate frame_size matches camera on startup

---

## Calibration Best Practices

### Before Demo Day

**Audio** (30 minutes before):
1. Set up microphone in actual demo position
2. Run calibration with typical room noise
3. Have teammate talk at normal volume during calibration
4. Copy thresholds into code, test for false positives

**Camera** (1 hour before):
1. Mount camera at final demo angle/distance
2. Place physical markers on table (TABLE, TRAY, PLATE)
3. Run calibrator, draw tight polygons around each area
4. Test marker detection in all zones
5. Verify no false MESSY_ON triggers from shadows/reflections

### During Demo

**If audio triggers incorrectly**:
- Quick fix: Increase `TRIGGER_DB` by 2-3 dB (make less sensitive)
- Edit line 89, restart script

**If camera loses markers**:
- Check lighting (avoid direct sunlight, backlighting)
- Increase marker size (print at 50mm minimum)
- Adjust camera angle to reduce glare

---

## Calibration Tools Internals

### High-Pass Filter (Audio)

**Purpose**: Remove low-frequency noise (HVAC rumble, floor vibration)

**Implementation** (`sound-calibrate.py`, line 15):
```python
def hp1(x, sr, fc=100.0):
    # 1st-order high-pass: y[n] = a*(y[n-1] + x[n] - x[n-1])
    dt = 1.0 / sr
    RC = 1.0 / (2 * math.pi * fc)
    a = RC / (RC + dt)
    # ... filter loop ...
```

**Parameters**:
- `fc`: Cutoff frequency (default: 100 Hz)
- Lower fc removes more noise but may affect speech
- Higher fc preserves more low-frequency speech

**Effect**: 100 Hz cutoff typically **increases p95 by 2-4 dB** vs. unfiltered

---

### RMS to dBFS Conversion

**Formula**:
```python
rms = np.sqrt(np.mean(buf**2) + 1e-12)  # Add epsilon to avoid log(0)
db = 20 * log10(rms + 1e-12)
```

**dBFS Scale**:
- 0 dBFS = maximum possible signal (clipping)
- -6 dBFS = half maximum amplitude
- -20 dBFS = typical speech
- -40 dBFS = quiet room
- -60 dBFS = noise floor

**Normalization**: Input assumed ±1.0 range (float32 audio)

---

### ArUco Marker Detection

**Dictionary**: `DICT_4X4_50` (50 unique IDs, 4x4 bit grid)

**Detection Pipeline**:
1. Convert frame to grayscale
2. Adaptive thresholding (separate marker from background)
3. Find contour candidates
4. Decode bit pattern inside each candidate
5. Verify checksum, output ID + corner coordinates

**Accuracy Factors**:
- Marker size: 50mm minimum for 1m distance
- Lighting: Uniform, no harsh shadows
- Angle: <45° tilt from camera perpendicular
- Focus: Camera must be in focus at working distance

**Rejection Reasons**:
- Checksum fail (corrupted pattern)
- Insufficient contrast
- Occlusion (partial visibility)

---

*[Next: Development History →](WIKI-History.md)*