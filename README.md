
# Augmented Reality Kinematic Analyzer

A mobile AR and IoT-integrated physics analysis tool that tracks dual-projectile motion in real time and incorporates live environmental wind data.

> **Note:** Source code is kept private due to university thesis guidelines. This repository showcases system architecture, features, and demo media.

## System Demo
https://github.com/user-attachments/assets/b03c1877-9126-4752-834e-c42eb6cbbeee

## How It Works
1. **Computer Vision Tracking:** Uses OpenCV (HSV color-space filtering) inside Unity AR Foundation to detect and track two projectiles simultaneously.
2. **IoT Wind Telemetry:** Streams real-time wind speed data from an ESP32 anemometer via Bluetooth Low Energy (BLE).
3. **Physics Simulation:** Computes predicted trajectories using 4th-Order Runge-Kutta (RK4) numerical integration.

## Systems Involved
- **Engine & AR:** Unity, Unity AR Foundation, C#
- **Computer Vision:** OpenCV
- **Hardware / IoT:** ESP32, Anemometer Sensor, Bluetooth Low Energy (BLE)
