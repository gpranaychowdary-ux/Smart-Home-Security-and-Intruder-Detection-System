# Smart Home Monitoring System using ESP32

## Project Overview

The **Smart Home Monitoring System using ESP32** is an IoT-based security project designed to monitor indoor environments and detect unauthorized movement using a PIR motion sensor.

The ESP32 microcontroller processes sensor data and provides real-time alerts through an OLED display, LED and buzzer. The system also integrates with the Blynk IoT platform to enable remote monitoring and notifications through a mobile application or web dashboard.

This project is developed and simulated using the Wokwi online simulator.

## Objectives

- To develop an IoT-based smart home security system.
- To detect human movement using a PIR sensor.
- To display real-time monitoring status on an OLED display.
- To activate an LED and buzzer when motion is detected.
- To enable remote monitoring using the Blynk IoT platform.
- To understand ESP32-based embedded systems and IoT communication.

## Components Used

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 1 |
| PIR Motion Sensor | 1 |
| OLED Display (128×64) | 1 |
| LED | 1 |
| Buzzer | 1 |
| Resistor | As required |
| Jumper Wires | As required |

## Hardware and Software Requirements

**Hardware:**
- ESP32 Development Board
- PIR Motion Sensor
- OLED Display
- LED and Buzzer

**Software and Platforms:**
- Arduino IDE / VS Code
- PlatformIO
- Wokwi Simulator
- Blynk IoT Platform
- GitHub

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| PIR OUT | GPIO 33 |
| LED | GPIO 25 |
| Buzzer | GPIO 26 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| OLED VCC | 3.3V |
| OLED GND | GND |

## Circuit Diagram

![Circuit Diagram](images/circuit.png)

## Wokwi Simulation

### Complete Circuit

![Complete Simulation](images/circuit.png)

### Normal Condition

![Normal Condition](images/simulation-normal.png)

### Motion Detected Condition

![Motion Detected](images/simulation-motion.png)

## Working Principle

1. The PIR sensor continuously monitors the surrounding environment for human movement.
2. The ESP32 receives the sensor output through GPIO 33.
3. When no motion is detected, the system displays the normal monitoring status on the OLED.
4. When motion is detected, the ESP32 activates the LED and buzzer.
5. The OLED display updates the motion detection status.
6. Through Blynk IoT integration, the monitoring status and alerts can be accessed remotely.

## Blynk IoT Integration

The Blynk IoT platform is used for remote monitoring and notification functionality.

Features include:
- Real-time motion status monitoring.
- Remote dashboard access.
- Motion detection event notifications.
- IoT-based smart home security monitoring.

### Blynk Dashboard

![Blynk Dashboard](images/blynk-dashboard.png)

## Source Code

The ESP32 Arduino source code is available in:

`src/main.cpp`

## Simulation Platform

This project is simulated using Wokwi.

**Wokwi:** https://wokwi.com/

## Applications

- Smart home security systems.
- Indoor motion monitoring.
- Office security monitoring.
- IoT-based surveillance systems.
- Remote security alert systems.

## Future Scope

- Integration of ESP32-CAM for live video monitoring.
- Addition of multiple PIR sensors for wider coverage.
- Integration with cloud databases for event history.
- Mobile application improvements.
- Integration of additional sensors for environmental monitoring.

## Conclusion

The Smart Home Monitoring System using ESP32 demonstrates the implementation of an IoT-based security monitoring solution. By combining PIR motion detection, OLED display, LED, buzzer and Blynk IoT integration, the project provides real-time motion monitoring and remote alert functionality.

This project provides practical knowledge of ESP32 programming, embedded systems, sensor interfacing and IoT application development.

## Project Credits

**Organized by:** Maincrafts Technology

**Project Domain:** Embedded Systems and Internet of Things (IoT)

**Platform:** ESP32 | Wokwi | Blynk IoT

---

⭐ If you find this project useful, consider giving this repository a star!
