# Satellite-Based Fish Hotspot Detection and Navigation System

Embedded real-time navigation system using PIC16F877A and ESP32 to guide
fishermen toward satellite-detected fish hotspots using directional calculation
and cloud-integrated firmware.

## Features
- Dual MCU architecture — PIC16F877A + ESP32
- Cloud data integration via Google Sheets API
- UART communication between microcontrollers
- Real-time distance and directional calculation
- Field-deployable low-power design

## Hardware
- PIC16F877A microcontroller
- ESP32 (Wi-Fi + BLE)
- GPS module
- Display unit for navigation output
- IDE: MPLAB X IDE, Arduino IDE

## How It Works
1. ESP32 fetches satellite fish hotspot coordinates from Google Sheets
2. Data is sent to PIC16F877A via UART
3. PIC calculates distance and bearing to the hotspot
4. Direction is displayed to guide the fisherman in real time

## Applications
- Smart fishing navigation
- UAV waypoint guidance (adaptable)
- IoT-based field navigation systems

## Author
Thulasiraman S — Embedded Systems Engineer (R&D)
