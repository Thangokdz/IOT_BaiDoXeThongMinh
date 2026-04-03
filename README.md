# Smart Parking System (IoT)

## Description
This project is an IoT-based smart parking system that detects vehicle presence, manages gate access, and monitors parking slot availability in real time.

## Features
- Detect vehicles using ultrasonic sensor (HC-SR04)
- Automatically open/close gate using servo motor
- Buzzer notification when gate operates
- Monitor 4 parking slots using LDR sensors
- LED indicators for each parking slot (occupied/empty)
- Real-time status updates via Serial (UART)
- Only sends data when state changes (optimized communication)

## Hardware Components
- Arduino Uno
- Ultrasonic Sensor (HC-SR04)
- Servo Motor
- Buzzer
- 4x LDR sensors
- 4x LEDs
- Resistors
- Breadboard & jumper wires

## Working Principle
- When a vehicle is detected within a threshold distance, the gate opens automatically
- After the vehicle passes, the system waits for 5 seconds and closes the gate
- Each parking slot is monitored using LDR sensors:
  - High light → slot empty
  - Low light → slot occupied
- LEDs indicate slot status
- System sends updates via Serial only when there is a change in state

## Demo
![z7687872061228_dd2b20219d25e7420729c6a0b778c01a](https://github.com/user-attachments/assets/82887f59-e11d-4f67-987c-2a861577103a)


## Images
<img width="695" height="515" alt="Screenshot 2026-03-13 030249" src="https://github.com/user-attachments/assets/8109d338-ec51-4b66-a8a0-eec470bc6e93" />
