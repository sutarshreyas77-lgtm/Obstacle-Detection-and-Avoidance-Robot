## Obstacle Detection and Avoidance Robot

## Overview
An autonomous mobile robot developed using Arduino Uno, HC-SR04 ultrasonic sensor, servo motor, and L293D motor driver for real-time obstacle detection and intelligent navigation. The robot continuously scans its surroundings, detects obstacles, and automatically selects a safe path to avoid collisions.

## Features
- Real-time obstacle detection
- Autonomous navigation
- Servo-based environmental scanning
- Intelligent path selection
- Collision avoidance mechanism
- Embedded C programming on Arduino

## Hardware Components
- Arduino Uno
- HC-SR04 Ultrasonic Sensor
- L293D Motor Driver IC
- Servo Motor (SG90)
- DC Gear Motors
- Robot Chassis
- Battery Pack

## Software Used
- Arduino IDE
- Embedded C
- Proteus Simulation

## Working Principle
1. Ultrasonic sensor measures the distance to nearby obstacles.
2. If an obstacle is detected within a predefined range, the robot stops.
3. The servo motor rotates the ultrasonic sensor to scan left and right directions.
4. Arduino compares the measured distances.
5. The robot moves in the direction with maximum clearance.
6. Continuous scanning enables autonomous obstacle avoidance.


## 📈 Results
- Successfully detected obstacles in real time.
- Implemented autonomous navigation and path selection.
- Improved collision avoidance using servo-based scanning.
- Stable operation on indoor testing environments.

## 🔮 Future Enhancements
- IoT Monitoring using ESP32
- GPS-based Navigation
- Bluetooth/Wi-Fi Control
- AI-based Path Planning
- Camera-based Object Detection

## 👨‍💻 Author
**Shreyas sutar**
