# System Architecture

> **Navigation**: [Home](WIKI.md) | [Architecture](WIKI-Architecture.md) | [Calibration](WIKI-Calibration.md) | [History](WIKI-History.md) | [Technical Debt](WIKI-TechnicalDebt.md)

---

## Overview
```
┌──────────────────────────────────────────────────────────────┐
│                      Python Main Script                       │
│              (no-quiet-only-loud-merged.py)                   │
│                                                                │
│  ┌─────────────────┐  ┌──────────────────┐  ┌─────────────┐ │
│  │ Camera Module   │  │  Audio Module    │  │Serial Module│ │
│  │ (OpenCV ArUco)  │  │  (sounddevice)   │  │ (pyserial)  │ │
│  └────────┬────────┘  └────────┬─────────┘  └──────┬──────┘ │
└───────────┼────────────────────┼────────────────────┼────────┘
            │                    │                    │
            ▼                    ▼                    ▼
    ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
    │ USB Camera   │     │ USB Mic     │     │  Arduino    │
    │ (1920x1080)  │     │ (44.1 kHz)  │     │  Uno/Nano   │
    └──────────────┘     └─────────────┘     └──────┬──────┘
                                                     │
                                                     ▼
                                              ┌─────────────┐
                                              │  LED Strip  │
                                              │ (30 pixels) │
                                              └─────────────┘
```

---

## Component Breakdown

### 1. Computer Vision Module

**Purpose**: Track ArUco marker positions to detect tool movement across zones

**Implementation**:
```python
# Core detection (simplified)
import cv2
aruco_dict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_4X4_50)
detector = cv2.aruco.ArucoDetector(aruco_dict)
corners, ids, _ = detector.detectMarkers(frame)
```

**Features**:
- **Marker IDs**: 10-50 (DICT_4X4_50 dictionary)
- **Zone mapping**: Polygon-based ROI from `zones.json`
- **State tracking**: IN_ZONE, OUT_OF_ZONE, MISSING
- **Timeout logic**: Clear state after 5s if marker lost

**Configuration**:
- **Camera index**: Hardcoded to `0` (line ~25)
- **Resolution**: Attempts 1920x1080, falls back to default
- **Zone definitions**: Loaded from `config/zones.json` (or `zones.json` depending on version)

**Issues**:
- No fallback if camera disconnects
- Hardcoded camera index (no multi-camera support)
- Zone JSON path inconsistent across versions
- No validation if resolution doesn't match calibration

**macOS Specifics**:
- Uses `cv2.CAP_AVFOUNDATION` backend for MacBook cameras
- Windows/Linux may require different backend flags

---

### 2. Audio Detection Module

**Purpose**: Monitor room noise level to detect violations

**Implementation**:
```python
# Simplified RMS calculation
import sounddevice as sd
import numpy as np

def audio_callback(indata, frames, time_info, status):
    mono = indata[:, 0]
    rms = np.sqrt(np.mean(mono**2))
    db = 20 * np.log10(rms + 1e-12)
    # Compare db against TRIGGER_THRESHOLD
```

**Features**:
- **High-pass filter**: 100 Hz cutoff (removes HVAC noise)
- **Block size**: 1024 samples
- **Sample rate**: 44100 Hz (configurable)
- **Threshold logic**: 
  - `db > TRIGGER_DB` for ≥400 ms → `NOISY_ON`
  - `db < RELEASE_DB` for ≥600 ms → `NOISY_OFF`

**Configuration**:
- **Input device**: Hardcoded after running calibration tool
- **Thresholds**: Hardcoded in lines 89-91 (example: -32.1 dBFS trigger, -36.1 dBFS release)
- **No runtime adjustment**: Must edit code to change thresholds

**Issues**:
- Thresholds not saved to config file
- No adaptive noise cancellation
- Calibration required per room/microphone position
- No visual indicator of current audio level (debug only)

---

### 3. Serial Communication Module

**Purpose**: Send commands to Arduino for LED control

**Protocol**:
```python
# Command format: newline-terminated strings
ser.write(b'DEFAULT_GREEN\n')  # System ready
ser.write(b'SWITCH_TASK\n')    # Blue blink (task rotation)
ser.write(b'ALARM_ON\n')       # Red blink (noise violation)
ser.write(b'YELLOW_BLINK\n')   # Yellow blink (marker out of zone)
ser.write(b'OFF\n')            # Turn off LEDs
```

**Configuration**:
- **Serial port**: Hardcoded to `/dev/tty.usbserial-*` (line 47)
- **Baud rate**: 9600 (must match Arduino)
- **No handshake**: Arduino never sends acknowledgment

**Issues**:
- **Platform-specific paths**: 
  - macOS: `/dev/tty.usbserial-*`
  - Windows: `COM3`, `COM4`, etc.
  - Linux: `/dev/ttyUSB0`, `/dev/ttyACM0`
- **No auto-detection**: Must manually find port with `ls /dev/tty.*`
- **No error recovery**: Serial disconnect = program crash
- **No state verification**: Python assumes Arduino received command

**Attempted Fix (Not Merged)**:
```python
# Week 5 proposal: Auto-detect serial port
import serial.tools.list_ports
ports = serial.tools.list_ports.comports()
arduino_port = next((p.device for p in ports if 'Arduino' in p.description), None)
```
**Rejection reason**: "Don't break working Mac setup before demo"

---

### 4. Arduino Firmware

**File**: `merged-arduino/merged-arduino.ino`  
**Library**: Adafruit_NeoPixel

**State Machine**:
```cpp
enum State { OFF, GREEN, BLUE_BLINK, RED_BLINK, YELLOW_BLINK, PINK_BLINK };
```

**Command Mapping**:
| Command | State | LED Behavior |
|---------|-------|--------------|
| `DEFAULT_GREEN` | GREEN | Steady green (system ready) |
| `SWITCH_TASK` | BLUE_BLINK | Flash blue 200ms on/off |
| `ALARM_ON` | RED_BLINK | Flash red 250ms on/off |
| `YELLOW_BLINK` | YELLOW_BLINK | Flash yellow 350ms on/off |
| `PINK_BLINK` | PINK_BLINK | Flash pink 400ms on/off (reserved) |
| `OFF` | OFF | All LEDs off |

**Implementation Details**:
- **Non-blocking blink**: Uses `millis()` instead of `delay()` to maintain serial responsiveness
- **Per-state timing**: Each color has different blink cadence for visual distinction
- **No acknowledgment**: Arduino silently switches state, no feedback to Python

**Hardware Configuration** (Hardcoded):
- **LED count**: 30 pixels (`NUMPIXELS`)
- **Data pin**: D6 (`PIN`)
- **Serial baud**: 9600

**Issues**:
- No runtime configuration (must recompile to change LED count/pin)
- No state echo (Python can't verify which mode is active)
- Invalid commands silently ignored (no error feedback)

**Code Quality**: ✅ Clean state machine, proper non-blocking IO

---

## Data Flow

### Typical Operation Sequence
```
1. System Startup
   Python → Arduino: "DEFAULT_GREEN\n"
   LED: Steady green

2. Task Rotation Timer (every 60-70s)
   Python timer expires
   Python → Arduino: "SWITCH_TASK\n"
   LED: Blue blink (5s countdown voice prompt)

3. Noise Violation Detected
   Microphone: RMS > TRIGGER_DB for 400ms
   Python → Arduino: "ALARM_ON\n"
   LED: Red blink + TTS "Please keep it down"

4. Marker Out of Zone
   Camera: Marker 10 detected outside all zones for 1s
   Python → Arduino: "YELLOW_BLINK\n"
   LED: Yellow blink + TTS "Tools out of place"

5. Violation Resolved
   Condition cleared (noise drops, marker returns)
   Python → Arduino: "DEFAULT_GREEN\n"
   LED: Return to steady green
```

---

## Configuration Files

### zones.json

**Purpose**: Store camera zone polygon coordinates  
**Location**: `config/zones.json` (or `zones.json` depending on version)

**Format**:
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
    },
    {
      "name": "PLATE",
      "pts": [[850, 300], [1100, 300], [1100, 550], [850, 550]]
    }
  ]
}
```

**Issues**:
- Multiple copies in `code-archive/` with different coordinates
- Path hardcoded in main script (line ~30)
- No validation if frame_size mismatches camera resolution
- Polygon points not rescaled if camera resolution changes

---

## Threading Model

**Main Script** (single-threaded with callbacks):
```python
# Audio callback (runs in separate thread by sounddevice)
def audio_callback(indata, frames, time_info, status):
    # Process audio → check thresholds → set flags

# Main loop (synchronous)
while True:
    ret, frame = cap.read()           # Blocking camera read
    detect_markers(frame)             # Process vision
    check_audio_flags()               # Check audio state
    send_serial_commands()            # Update Arduino
    handle_timer()                    # Task rotation logic
```

**Potential Race Conditions**:
- Audio callback sets flags, main loop reads flags (no mutex)
- Serial writes may occur during callback execution
- **In practice**: Not observed due to Python GIL (Global Interpreter Lock)

**Performance**:
- Camera: ~15-20 FPS (limited by ArUco detection, not capture)
- Audio: 1024-sample blocks @ 44.1 kHz = ~23 ms latency
- Serial: 9600 baud = ~1 ms per command

---

## Dependencies

**Python Libraries**:
```
opencv-python>=4.8           # Camera capture and ArUco detection
opencv-contrib-python>=4.8   # ArUco dictionary (DICT_4X4_50)
numpy>=1.24                  # Array operations (RMS calculation)
pyserial>=3.5                # Arduino serial communication
sounddevice>=0.4             # Audio input stream
```

**Arduino Libraries**:
```
Adafruit_NeoPixel            # WS2812B LED control
```

**System Requirements**:
- macOS 14.x (for current serial port paths)
- Python 3.11+ (f-string and type hint support)
- Arduino IDE 2.x (for firmware upload)

---

## Performance Characteristics

| Metric | Value | Notes |
|--------|-------|-------|
| Camera FPS | 15-20 | Limited by ArUco detection CPU |
| Audio latency | ~23 ms | 1024 samples @ 44.1 kHz |
| Serial command delay | ~1 ms | 9600 baud (9 bytes typical) |
| LED response time | ~50-100 ms | Command + Arduino state switch |
| Memory usage | ~200 MB | Python + OpenCV + audio buffers |

**Bottlenecks**:
- ArUco detection CPU-intensive (single-threaded)
- Camera capture blocks main loop (~50 ms per frame)
- No GPU acceleration for vision processing

---

*[Next: Calibration Guide →](WIKI-Calibration.md)*