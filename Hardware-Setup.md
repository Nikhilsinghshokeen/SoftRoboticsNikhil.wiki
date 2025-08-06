# Hardware Setup Guide

This guide covers all hardware components and their connections for the Visual Gesture Control system.

## Hardware Requirements

### Core Components
- **Arduino Uno** (or compatible board)
- **DC-DC Buck Converter** (for power regulation)
- **5 A20BHM Servo Motors** (for finger actuation)
- **16-Channel 12-bit PWM/Servo Driver** (PCA9685)

### Additional Components
- **Webcam** (USB camera for hand tracking)
- **Power Supply** (12V, 2A minimum)
- **Jumper Wires** (for connections)
- **Breadboard** (for prototyping)
- **3D Printed Hand Structure** (or equivalent gripper mechanism)

## Component Connections

### PWM Driver Connections
```
SCL (Clock)  → Arduino SCL pin (Red wire)
SDA (Data)   → Arduino SDA pin (Blue wire)
Data         → Arduino Digital Pin 7 (White wire)
GND          → Arduino GND (Green wire)
VCC          → 3.3V Power (Black wire)
```

### Servo Motor Connections
Connect the 5 servo motors to the PWM driver:

| Finger | Servo Driver Channel | Arduino Pin | Color Code |
|--------|---------------------|-------------|------------|
| Thumb  | Channel 0           | Pin 9       | Red        |
| Index  | Channel 1           | Pin 10      | Blue       |
| Middle | Channel 2           | Pin 11      | White      |
| Ring   | Channel 3           | Pin 12      | Green      |
| Pinky  | Channel 4           | Pin 13      | Black      |

### Power Supply Setup
- Connect **12V power supply** to the DC-DC buck converter
- Set buck converter output to **5V** for servo motors
- Connect **5V output** to PWM driver VCC

## Assembly Steps

### Step 1: Power System
1. Connect 12V power supply to DC-DC buck converter input
2. Adjust buck converter output to 5V using the potentiometer
3. Connect 5V output to PWM driver VCC pin
4. Connect ground from buck converter to PWM driver GND

### Step 2: Arduino Connections
1. Connect Arduino SCL pin to PWM driver SCL
2. Connect Arduino SDA pin to PWM driver SDA
3. Connect Arduino Digital Pin 7 to PWM driver Data pin
4. Connect Arduino GND to PWM driver GND

### Step 3: Servo Motor Installation
1. Mount servo motors to the 3D printed hand structure
2. Connect each servo to the corresponding PWM driver channel
3. Ensure proper cable routing to avoid interference
4. Test each servo individually before final assembly

### Step 4: Camera Setup
1. Connect USB webcam to computer
2. Position camera for optimal hand tracking
3. Ensure adequate lighting for hand detection
4. Test camera functionality

## Testing Hardware

### Individual Component Testing
1. **Power Supply Test**: Verify 5V output with multimeter
2. **Arduino Test**: Upload basic blink sketch
3. **Servo Test**: Test each servo with Arduino IDE
4. **Camera Test**: Use `test_camera.py` script

### Integration Testing
1. Upload `arduino_servo_control.ino` to Arduino
2. Run `hand_tracking_robot.py` to test full system
3. Verify servo response to hand movements
4. Check for any connection issues

## Troubleshooting Hardware Issues

### Common Problems
- **Servos not moving**: Check power supply voltage and connections
- **Arduino not detected**: Verify USB connection and port selection
- **Camera not working**: Check USB connection and permissions
- **PWM driver issues**: Verify I2C connections and address

### Debugging Steps
1. Use multimeter to check voltage levels
2. Test components individually
3. Check all wire connections
4. Verify Arduino code upload success

## Safety Considerations
- Always disconnect power before making connections
- Use appropriate wire gauges for current requirements
- Ensure proper grounding to prevent electrical issues
- Keep components away from moisture and heat sources 