# Technical Specifications

This page contains detailed technical specifications and implementation details for the Visual Gesture Control system.

## System Architecture

### Overview
The system consists of three main components:
1. **Computer Vision Pipeline** (Python + MediaPipe + OpenCV)
2. **Control System** (Arduino + PWM Driver)
3. **Actuation System** (Servo Motors + Mechanical Hand)

### Data Flow
```
Camera → MediaPipe → Hand Landmarks → Angle Calculation → Serial Communication → Arduino → PWM Driver → Servo Motors
```

## MediaPipe Hand Tracking

### Landmark Detection
- **21 landmarks** per hand
- **Real-time processing** at 30 FPS
- **Single hand detection** (configurable for multiple hands)
- **Joint angle calculation** for each finger

### Landmark Mapping
```
Landmark 0: Wrist
Landmarks 1-4: Thumb
Landmarks 5-8: Index finger
Landmarks 9-12: Middle finger
Landmarks 13-16: Ring finger
Landmarks 17-20: Pinky finger
```

### Performance Specifications
- **Detection Confidence**: 0.7 (default, adjustable)
- **Tracking Confidence**: 0.7 (default, adjustable)
- **Processing Resolution**: 640x480 (configurable)
- **Latency**: <100ms typical

## Servo Control System

### Hardware Specifications
- **Servo Motors**: 5x A20BHM (or compatible)
- **PWM Driver**: PCA9685 16-Channel 12-bit
- **PWM Frequency**: 50Hz
- **Angle Range**: 0-180 degrees
- **Power Supply**: 5V, 2A minimum

### Control Parameters
- **Update Rate**: 10Hz (configurable)
- **Smooth Interpolation**: Enabled
- **Angle Mapping**: Configurable for different hand sizes
- **Safety Limits**: 0-180 degree bounds

### Servo Channel Mapping
| Finger | Channel | Arduino Pin | Default Range |
|--------|---------|-------------|---------------|
| Thumb  | 0       | 9           | 0-90°         |
| Index  | 1       | 10          | 0-180°        |
| Middle | 2       | 11          | 0-180°        |
| Ring   | 3       | 12          | 0-180°        |
| Pinky  | 4       | 13          | 0-180°        |

## Communication Protocol

### Serial Communication
- **Baud Rate**: 115200
- **Protocol**: ASCII
- **Format**: `T:angle I:angle M:angle R:angle P:angle`
- **Termination**: Newline character

### Message Format
```
T:45 I:90 M:120 R:60 P:30
```
Where:
- T = Thumb angle
- I = Index finger angle
- M = Middle finger angle
- R = Ring finger angle
- P = Pinky finger angle

### Error Handling
- **Timeout**: 1 second
- **Retry Logic**: 3 attempts
- **Fallback**: Safe position (90° for all servos)

## Software Architecture

### Python Components
```python
# Core modules
import cv2              # Computer vision
import mediapipe as mp  # Hand tracking
import numpy as np      # Numerical operations
import serial          # Arduino communication
```

### Key Functions
1. **`detect_hand_landmarks()`**: MediaPipe hand detection
2. **`calculate_finger_angles()`**: Joint angle computation
3. **`send_to_arduino()`**: Serial communication
4. **`map_angles_to_servos()`**: Angle mapping and scaling

### Configuration Parameters
```python
# Camera settings
CAMERA_INDEX = 0
FRAME_WIDTH = 640
FRAME_HEIGHT = 480
FPS = 30

# MediaPipe settings
DETECTION_CONFIDENCE = 0.7
TRACKING_CONFIDENCE = 0.7
MAX_NUM_HANDS = 1

# Serial settings
SERIAL_PORT = '/dev/ttyACM0'
BAUD_RATE = 115200
TIMEOUT = 1

# Servo settings
SERVO_UPDATE_RATE = 10  # Hz
SMOOTH_INTERPOLATION = True
```

## Arduino Implementation

### Hardware Connections
```
PWM Driver (PCA9685):
- SCL → Arduino SCL (A5)
- SDA → Arduino SDA (A4)
- VCC → 5V
- GND → GND
```

### Arduino Libraries
- **Wire.h**: I2C communication
- **Adafruit_PWMServoDriver.h**: PWM servo control
- **SoftwareSerial.h**: Serial communication (if needed)

### Main Functions
1. **`setup()`**: Initialize I2C and PWM driver
2. **`loop()`**: Read serial data and control servos
3. **`parseSerialData()`**: Parse incoming angle data
4. **`setServoAngle()`**: Set individual servo positions

## Performance Metrics

### Timing Analysis
- **Camera Capture**: ~33ms (30 FPS)
- **MediaPipe Processing**: ~20-30ms
- **Angle Calculation**: ~1ms
- **Serial Communication**: ~10ms
- **Servo Movement**: ~100-200ms

### Resource Usage
- **CPU**: 20-40% (depending on system)
- **Memory**: ~200MB RAM
- **GPU**: Optional acceleration available

### Accuracy Metrics
- **Hand Detection**: >95% (good lighting)
- **Landmark Accuracy**: ±2-3 pixels
- **Angle Precision**: ±2-3 degrees
- **Servo Positioning**: ±1 degree

## Calibration and Tuning

### Camera Calibration
- **Intrinsic Parameters**: Auto-detected
- **Distortion Correction**: Built into OpenCV
- **Exposure Control**: Auto or manual

### Hand Tracking Tuning
```python
# Adjust detection sensitivity
min_detection_confidence = 0.5  # Lower = more sensitive
min_tracking_confidence = 0.5   # Lower = more responsive

# Adjust processing resolution
frame_width = 320   # Lower = faster processing
frame_height = 240  # Lower = faster processing
```

### Servo Calibration
```python
# Angle mapping for different hand sizes
ANGLE_MAPPING = {
    'thumb': {'min': 0, 'max': 90, 'offset': 0},
    'index': {'min': 0, 'max': 180, 'offset': 0},
    'middle': {'min': 0, 'max': 180, 'offset': 0},
    'ring': {'min': 0, 'max': 180, 'offset': 0},
    'pinky': {'min': 0, 'max': 180, 'offset': 0}
}
```

## Safety Features

### Hardware Safety
- **Voltage Protection**: 5V regulation
- **Current Limiting**: 2A maximum
- **Servo Limits**: 0-180 degree bounds
- **Emergency Stop**: Software kill switch

### Software Safety
- **Input Validation**: Angle bounds checking
- **Timeout Protection**: Communication timeout
- **Error Recovery**: Automatic retry logic
- **Graceful Degradation**: Fallback to safe positions

## Future Enhancements

### Planned Improvements
- **Multi-hand Support**: Track multiple hands
- **Gesture Recognition**: Predefined gesture library
- **Machine Learning**: Improved accuracy with training
- **Wireless Control**: Bluetooth/WiFi communication

### Scalability
- **Modular Design**: Easy component replacement
- **Configuration Files**: External parameter tuning
- **Plugin Architecture**: Extensible functionality
- **API Interface**: REST API for external control

## References

### Technical Documentation
- [MediaPipe Hand Tracking](https://google.github.io/mediapipe/solutions/hands)
- [OpenCV Documentation](https://docs.opencv.org/)
- [Arduino Reference](https://www.arduino.cc/reference/)
- [PCA9685 Datasheet](https://www.nxp.com/docs/en/data-sheet/PCA9685.pdf)

### Research Papers
- [MediaPipe: A Framework for Building Perception Pipelines](https://arxiv.org/abs/1906.08172)
- [Real-time Hand Tracking and Gesture Recognition](https://ieeexplore.ieee.org/document/...)

### Related Projects
- [OpenCV Hand Tracking](https://github.com/opencv/opencv)
- [Arduino Servo Control](https://www.arduino.cc/en/Tutorial/Sweep)
- [Soft Robotics Research](https://wpi.edu/academics/departments/robotics-engineering) 