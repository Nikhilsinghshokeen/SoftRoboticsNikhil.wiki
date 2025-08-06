# Troubleshooting Guide

This guide helps you diagnose and fix common issues with the Visual Gesture Control system.

## Quick Diagnostic Checklist

Before diving into specific issues, run through this checklist:

- [ ] Camera is connected and recognized
- [ ] Arduino is connected and port is correct
- [ ] All Python dependencies are installed
- [ ] Arduino code is uploaded successfully
- [ ] Hardware connections are secure
- [ ] Power supply is providing correct voltage

## Common Issues and Solutions

### Camera Issues

#### Camera Not Detected
**Symptoms**: Camera not opening, black screen, or "No camera found" error

**Solutions**:
```bash
# Check camera permissions
ls -l /dev/video*

# Test camera access
v4l2-ctl --list-devices

# Reinstall OpenCV if needed
pip3 uninstall opencv-python
pip3 install opencv-python

# Check camera index in code
# Try different camera indices (0, 1, 2)
```

**Additional Steps**:
1. Try different USB ports
2. Check if camera works with other applications
3. Update camera drivers
4. Restart the system

#### Poor Camera Performance
**Symptoms**: Low frame rate, lag, or choppy video

**Solutions**:
```python
# Reduce camera resolution in hand_tracking_robot.py
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)

# Lower MediaPipe confidence threshold
mp_hands = mp.solutions.hands.Hands(
    static_image_mode=False,
    max_num_hands=1,
    min_detection_confidence=0.5,  # Lower this value
    min_tracking_confidence=0.5
)
```

### Arduino Issues

#### Arduino Not Connected
**Symptoms**: "Serial port not found" or "Arduino not responding"

**Solutions**:
```bash
# Check serial ports
ls /dev/tty*

# Check user permissions
groups $USER

# Test serial communication
python3 -c "import serial; print('PySerial installed successfully')"

# Check Arduino IDE port selection
```

**Additional Steps**:
1. Try different USB cables
2. Check Arduino board selection in IDE
3. Verify Arduino code upload success
4. Restart Arduino IDE

#### Servo Movement Issues
**Symptoms**: Servos not moving, jerky movement, or incorrect positioning

**Solutions**:
1. **Check power supply voltage** (should be 5V)
2. **Verify servo connections** to PWM driver
3. **Check PWM driver address** (default: 0x40)
4. **Test individual servos** with Arduino IDE

```bash
# Test servo with Arduino IDE
# Upload basic servo test sketch
```

### MediaPipe Issues

#### Hand Detection Problems
**Symptoms**: Hands not detected, false positives, or unstable tracking

**Solutions**:
```python
# Adjust detection confidence
mp_hands = mp.solutions.hands.Hands(
    static_image_mode=False,
    max_num_hands=1,
    min_detection_confidence=0.7,  # Increase for more accuracy
    min_tracking_confidence=0.7
)

# Improve lighting conditions
# Ensure hand is clearly visible
# Remove background clutter
```

#### Performance Issues
**Symptoms**: High CPU usage, slow processing

**Solutions**:
```python
# Reduce processing resolution
# Skip frames if needed
# Use GPU acceleration if available
```

### Python Environment Issues

#### Import Errors
**Symptoms**: "Module not found" errors

**Solutions**:
```bash
# Check if virtual environment is activated
which python

# Reinstall packages
pip install -r requirements.txt

# Check Python version
python --version
```

#### Version Conflicts
**Symptoms**: Incompatible library versions

**Solutions**:
```bash
# Create fresh virtual environment
python3 -m venv new_env
source new_env/bin/activate
pip install -r requirements.txt
```

## System-Specific Issues

### Linux Issues

#### Permission Problems
```bash
# Fix camera permissions
sudo usermod -a -G video $USER

# Fix serial port permissions
sudo usermod -a -G dialout $USER

# Log out and log back in
```

#### Missing Dependencies
```bash
# Install system dependencies
sudo apt install -y libgl1-mesa-glx libglib2.0-0 libsm6 libxext6
```

### Windows Issues

#### WSL2 Camera Access
```bash
# Enable camera in WSL2
# Add to /etc/wsl.conf:
[automount]
options = "metadata"
```

#### COM Port Issues
- Check Device Manager for COM port number
- Update Arduino drivers
- Try different USB ports

### macOS Issues

#### Camera Permissions
- Grant camera access in System Preferences
- Check Security & Privacy settings
- Restart applications after permission changes

## Performance Optimization

### System-Level Optimizations
- **Close unnecessary applications**
- **Use USB 3.0** for camera
- **Ensure adequate cooling**
- **Monitor CPU usage**

### Code-Level Optimizations
```python
# Reduce frame processing
# Use threading for I/O operations
# Optimize MediaPipe parameters
# Cache frequently used calculations
```

## Debugging Tools

### Built-in Testing Scripts
```bash
# Test camera
python3 test_camera.py

# Test Arduino communication
# Use Arduino IDE Serial Monitor
```

### Manual Testing
1. **Test camera with other applications**
2. **Test Arduino with basic sketches**
3. **Test servos individually**
4. **Check voltage levels with multimeter**

## Getting Help

### Before Asking for Help
1. **Check this troubleshooting guide**
2. **Test components individually**
3. **Note exact error messages**
4. **Check system specifications**

### Useful Information to Provide
- Operating system and version
- Python version
- Error messages (exact text)
- Steps to reproduce the issue
- Hardware configuration

### Contact Information
- **GitHub Issues**: Create detailed issue reports
- **Email Support**: [Your Email]
- **WPI Robotics Department**: For academic support

## Prevention Tips

### Regular Maintenance
- **Keep software updated**
- **Check connections regularly**
- **Monitor system performance**
- **Backup configurations**

### Best Practices
- **Use virtual environments**
- **Test changes incrementally**
- **Document customizations**
- **Keep hardware clean and organized** 