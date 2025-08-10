# Software Installation Guide

This guide covers the complete software setup for the Visual Gesture Control system across different operating systems.

## System Requirements

### Operating System
- **Ubuntu 24.04.2** (recommended)
- **Windows 10/11** (with WSL2 for best compatibility)
- **macOS 10.15+**

### Python Version
- **Python 3.8+** (3.9 or 3.10 recommended)

## Step-by-Step Installation

### Step 1: System Preparation

#### Ubuntu/Debian
```bash
# Update package list
sudo apt update

# Install system dependencies
sudo apt install -y python3-pip python3-dev git curl

# Install additional system packages
sudo apt install -y libgl1-mesa-glx libglib2.0-0 libsm6 libxext6 libxrender-dev libgomp1
```

#### Windows (WSL2)
```bash
# In WSL2 Ubuntu terminal
sudo apt update
sudo apt install -y python3-pip python3-dev git
```

#### macOS
```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python dependencies
brew install python3
```

### Step 2: Python Environment Setup

#### Option A: Using Virtual Environment (Recommended)
```bash
# Create virtual environment
python3 -m venv hand_tracking_env

# Activate virtual environment
# On Ubuntu/macOS:
source hand_tracking_env/bin/activate
# On Windows:
# hand_tracking_env\Scripts\activate

# Upgrade pip
pip install --upgrade pip
```

#### Option B: Global Installation
```bash
# Upgrade pip
pip3 install --upgrade pip
```

### Step 3: Install Python Libraries

#### Using requirements.txt (Recommended)
```bash
# Clone or download the project
git clone <repository-url>
cd MediaPipeWPI

# Install all dependencies
pip3 install -r requirements.txt
```

#### Manual Installation
```bash
# Install required Python libraries
pip3 install opencv-python==4.8.1.78
pip3 install mediapipe==0.10.7
pip3 install numpy==1.24.3
pip3 install pyserial==3.5
```

### Step 4: Arduino IDE Setup

#### Install Arduino IDE
```bash
# Ubuntu
sudo apt install arduino

# Or download from https://www.arduino.cc/en/software
```

#### Install Required Libraries
1. Open Arduino IDE
2. Go to **Tools** → **Manage Libraries**
3. Search and install:
   - **Adafruit PWM Servo Driver Library**
   - **Wire** (usually pre-installed)

### Step 5: System Permissions

#### Camera Access
```bash
# Add user to video group
sudo usermod -a -G video $USER
```

#### Serial Port Access (for Arduino communication)
```bash
# Add user to dialout group
sudo usermod -a -G dialout $USER
```

**Important**: Log out and log back in for permission changes to take effect.

## Configuration

### Arduino Code Upload
1. Connect Arduino Uno to computer via USB
2. Open Arduino IDE
3. Open `arduino_servo_control.ino`
4. Select correct board: **Arduino Uno**
5. Select correct port (usually `/dev/ttyACM0` on Linux)
6. Click **Upload**

### Camera Configuration
1. Connect webcam to USB port
2. Test camera access:
```bash
python3 test_camera.py
```

### Serial Port Configuration
Check available serial ports:
```bash
ls /dev/tty*
```

Common ports:
- **Linux**: `/dev/ttyACM0` or `/dev/ttyUSB0`
- **Windows**: `COM3`, `COM4`, etc.
- **macOS**: `/dev/tty.usbmodem*`

## Testing Installation

### Test Individual Components

#### Test Camera Only
```bash
python3 test_camera.py
```

#### Test Arduino Communication
```bash
# Check if Arduino is detected
ls /dev/ttyACM*
```

#### Test Python Libraries
```bash
python3 -c "import cv2; print('OpenCV version:', cv2.__version__)"
python3 -c "import mediapipe as mp; print('MediaPipe version:', mp.__version__)"
python3 -c "import serial; print('PySerial installed successfully')"
```

## Troubleshooting Installation

### Common Installation Issues

#### Python Package Installation Failures
```bash
# Upgrade pip first
pip install --upgrade pip

# Install with verbose output
pip install -v opencv-python

# Try alternative installation methods
pip install --user opencv-python
```

#### Permission Issues
```bash
# Fix camera permissions
sudo chmod 666 /dev/video*

# Fix serial port permissions
sudo chmod 666 /dev/ttyACM*
```

#### Virtual Environment Issues
```bash
# Recreate virtual environment
rm -rf hand_tracking_env
python3 -m venv hand_tracking_env
source hand_tracking_env/bin/activate
pip install -r requirements.txt
```

## Performance Optimization

### System-Level Optimizations
- **Use USB 3.0** for better camera performance
- **Close unnecessary applications** to free up CPU
- **Use SSD storage** for faster file access
- **Ensure adequate RAM** (8GB minimum recommended)

### Python-Level Optimizations
- **Use virtual environment** to avoid conflicts
- **Install optimized OpenCV** if available
- **Monitor CPU usage** during operation
- **Adjust camera resolution** if experiencing lag

## Next Steps

After successful installation:
1. Follow the [Hardware Setup Guide](Hardware-Setup)
2. Test the complete system with `hand_tracking_robot.py`
3. Refer to [Troubleshooting Guide](Troubleshooting) if issues arise
4. Check [Technical Specifications](Technical-Specifications) for advanced configuration 