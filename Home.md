# MediaPipeWPI Wiki

Welcome to the comprehensive documentation for the Visual Gesture Control for Anthropomorphic Hand Gripper project!

## Quick Navigation

### Setup Guides
- **[Hardware Setup](Hardware-Setup)** - Complete hardware assembly and connection guide
- **[Software Installation](Software-Installation)** - Step-by-step software setup for all platforms

### Support & Troubleshooting
- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[Technical Specifications](Technical-Specifications)** - Detailed technical information and specifications

## Project Overview

This research project uses MediaPipe and OpenCV to create a visual pipeline that controls a soft hand gripper. The system tracks hand movements in real-time and translates them to servo motor movements for an anthropomorphic robotic hand.

### Key Features
- **Real-time hand tracking** using MediaPipe
- **5-degree-of-freedom** servo control
- **Cross-platform compatibility** (Linux, Windows, macOS)
- **Modular design** for easy customization

### System Components
1. **Computer Vision Pipeline** (Python + MediaPipe + OpenCV)
2. **Control System** (Arduino + PWM Driver)
3. **Actuation System** (Servo Motors + Mechanical Hand)

## Getting Started

### Prerequisites
- Python 3.8+
- Arduino IDE
- Webcam
- Arduino Uno + Servo Motors + PWM Driver

### Quick Start
1. Follow the [Hardware Setup](Hardware-Setup) guide
2. Complete the [Software Installation](Software-Installation)
3. Test the system with `python hand_tracking_robot.py`

## Documentation Structure

### For Beginners
Start with the setup guides:
1. [Hardware Setup](Hardware-Setup) - Assemble your hardware
2. [Software Installation](Software-Installation) - Install and configure software

### For Advanced Users
- [Technical Specifications](Technical-Specifications) - Deep dive into system architecture
- [Troubleshooting Guide](Troubleshooting) - Solve common issues

### For Developers
- [Technical Specifications](Technical-Specifications) - API documentation and implementation details
- Code comments and inline documentation in source files

## Support

### Getting Help
1. **Check the [Troubleshooting Guide](Troubleshooting)** first
2. **Search existing issues** on GitHub
3. **Create a new issue** with detailed information

### Contact Information
- **GitHub Issues**: For bug reports and feature requests
- **Email**: [Your Email] for direct support
- **WPI Robotics Department**: For academic inquiries

## Contributing

We welcome contributions! Please:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Project Information

- **Author**: Nikhil Shokeen
- **Institution**: Worcester Polytechnic Institute (WPI)
- **Mentor**: Neehaal Sharrma
- **License**: Research project - WPI Robotics Engineering Department

---

**Last Updated**: December 2024