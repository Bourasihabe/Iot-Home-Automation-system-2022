# Iot-Home-Automation-system-2022
Iot Home Automation system - Oct 2022

## Project Overview
This project is an IoT-based home automation system designed to improve safety, comfort, and energy efficiency within residential environments. The system integrates multiple sensors and actuators to automate common household functions while providing real-time environmental monitoring.

The solution is built around an ESP8266 microcontroller and enables remote data visualization and analysis through a cloud-based IoT platform.

---

## System Architecture

### Hardware Components
- ESP8266 microcontroller
- PIR motion sensor
- Relay module (lighting control)
- Soil moisture sensor
- MQ-7 gas sensor (air quality monitoring)
- DHT11 temperature and humidity sensor
- Actuators (lights, water pump)
- Power supply unit

### Software & Platforms
- Embedded firmware (ESP8266)
- ThingSpeak IoT platform
- Cloud-based data visualization and analytics

---

## Working Principle

### Smart Lighting Control
1. The PIR sensor detects human motion.
2. When motion is detected:
   - Lights are automatically switched ON using a relay.
3. Lights are switched OFF after inactivity to save energy.

### Smart Watering System
1. Soil moisture levels are continuously monitored.
2. When soil humidity drops below a threshold:
   - The irrigation system is automatically activated.
3. Watering stops once optimal soil moisture is reached.

### Environmental Monitoring
1. Sensors measure:
   - Air quality (CO levels)
   - Temperature
   - Humidity
2. All data is transmitted to the cloud for real-time monitoring and analysis.

---

## Key Features
- Automated lighting based on motion detection
- Smart irrigation using soil moisture sensing
- Real-time environmental monitoring
- Cloud-based data visualization using ThingSpeak
