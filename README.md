# 🩺 Smart Stress and Physiological Health Monitoring System Using ESP32

<p align="center">
  <b>An IoT-Based Physiological Monitoring System with a Self-Developed Flutter Mobile Application</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif" />
  <img src="https://img.shields.io/badge/Language-C%2FC%2B%2B-orange?style=for-the-badge&logo=cplusplus" />
  <img src="https://img.shields.io/badge/Mobile%20App-Flutter-02569B?style=for-the-badge&logo=flutter" />
  <img src="https://img.shields.io/badge/Language-Dart-0175C2?style=for-the-badge&logo=dart" />
  <img src="https://img.shields.io/badge/Project-IoT-green?style=for-the-badge" />
</p>

## 📌 Project Overview

The **Smart Stress and Physiological Health Monitoring System** is an ESP32-based embedded monitoring project developed to monitor selected physiological parameters using GSR and MAX30100 sensors.

The system measures changes in skin electrical response using a Galvanic Skin Response (GSR) sensor and estimates heart rate and peripheral oxygen saturation (SpO₂) using the MAX30100 pulse oximeter.

The ESP32 microcontroller collects and processes sensor information and transfers the readings to a self-developed mobile application using Bluetooth Low Energy (BLE) or USB communication.

The mobile application is developed using **Flutter and Dart**. It provides user login, hardware connection, real-time monitoring, data saving, historical record management and data export facilities.

## 🎯 Project Objectives

- To develop a portable physiological health monitoring system using ESP32.
- To measure skin electrical response using a GSR sensor.
- To estimate heart rate and SpO₂ using the MAX30100 sensor.
- To develop an algorithm-based GSR stress index.
- To establish communication between ESP32 and a smartphone.
- To develop a self-designed Flutter mobile application.
- To provide data saving, history management and data export facilities.

## ⚙️ Hardware Components

| Component | Purpose |
|---|---|
| ESP32 Development Board | Main microcontroller and processing unit |
| GSR Sensor | Detects changes in skin electrical response |
| MAX30100 Sensor | Estimates heart rate and SpO₂ |
| Connecting Wires | Hardware interfacing |
| USB Cable | Programming, power and supported wired communication |
| Smartphone | Runs the developed mobile application |

## 💻 Software Requirements

| Software / Technology | Purpose |
|---|---|
| Arduino IDE | ESP32 programming |
| Embedded C/C++ | Sensor interfacing and data processing |
| ESP32 Board Package | ESP32 development support |
| MAX30100 Library | Sensor communication and data processing |
| Flutter Framework | Mobile application development |
| Dart Programming Language | Application interface and logic |
| BLE / USB | Communication between ESP32 and smartphone |

## 🔬 Working Principle

### 1. GSR Sensor – Skin Conductance Monitoring

The GSR sensor detects changes in the electrical properties of the skin through electrodes placed in contact with the fingers.

Sweat gland activity is controlled by the sympathetic nervous system. Changes in sweat gland activity can affect skin moisture and electrical conductance.

The GSR module generates an analog output that is read by the ESP32 ADC. The collected digital readings are processed by the programmed algorithm to estimate a stress index.

**Note:** GSR indicates physiological arousal and does not directly diagnose psychological stress.

### 2. MAX30100 – Heart Rate and SpO₂ Monitoring

The MAX30100 uses red and infrared LEDs along with a photodetector to collect optical signals from the finger.

It works on the Photoplethysmography (PPG) principle. Changes in blood volume affect the received optical signal, which is processed to estimate:

- Heart Rate (BPM)
- Peripheral Oxygen Saturation (SpO₂ %)

The sensor communicates with the ESP32 through the I²C protocol.

### 3. ESP32 – Data Processing

The ESP32 acts as the central processing unit of the system.

Its main functions include:

- Collecting analog readings from the GSR sensor.
- Communicating with the MAX30100 through I²C.
- Processing GSR readings.
- Estimating the stress index.
- Obtaining heart rate and SpO₂ values.
- Transmitting processed information to the mobile application.

## 📱 Mobile Application – Flutter & Dart

A self-developed mobile application has been developed using Flutter and Dart to provide an interactive interface for physiological monitoring.

### Application Features

**1. User Login**

Provides a login interface for accessing the monitoring application.

**2. Hardware and Sensor Connection**

Establishes communication between the ESP32 monitoring unit and smartphone through the implemented BLE or USB mode.

**3. Real-Time Monitoring Dashboard**

Displays the following parameters:

- GSR Sensor Reading
- Estimated Stress Index (%)
- Heart Rate (BPM)
- SpO₂ (%)

**4. Data Saving**

Allows users to save collected monitoring information for future reference.

**5. Historical Data Management**

Provides access to previously saved monitoring records and allows users to review earlier readings.

**6. Data Export**

Allows users to export saved monitoring information for documentation and further analysis.

## 🔄 System Block Diagram

```text
       GSR SENSOR
            |
            v
      Analog Signal
            |
            v
        ESP32 ADC
            |
            v
      Digital Reading
            |
            v
   Processing Algorithm
            |
            v
   Estimated Stress Index
            |
            |
            v
      ESP32 Microcontroller
            ^
            |
      MAX30100 Sensor
            |
            v
    Heart Rate & SpO2
            |
            v
       BLE / USB
            |
            v
   Flutter Mobile Application
            |
     -------------------
     |        |        |
     v        v        v
  Monitor   History   Data Export
```

## 📊 Monitored Parameters

| Parameter | Sensor | Output |
|---|---|---|
| Skin Electrical Response | GSR | Sensor reading |
| Estimated Stress Index | GSR + ESP32 Algorithm | Percentage (%) |
| Heart Rate | MAX30100 | BPM |
| Oxygen Saturation | MAX30100 | SpO₂ (%) |

## 🚀 Project Workflow

1. Connect the GSR and MAX30100 sensors to the ESP32.
2. Power the ESP32 monitoring unit.
3. Place the fingers on the GSR electrodes and MAX30100 sensor.
4. Collect physiological information from both sensors.
5. Process the readings using the ESP32 firmware.
6. Establish communication with the smartphone.
7. Open the Flutter mobile application and log in.
8. Connect the monitoring hardware.
9. Observe real-time physiological parameters.
10. Save monitoring records.
11. Access historical records and export the available data.

## 🔮 Future Scope

- Integration of additional physiological sensors.
- Improvement of GSR signal filtering and stress estimation algorithms.
- Development of machine learning-based physiological pattern analysis.
- Graphical representation of historical monitoring data.
- Improved user profile and monitoring record management.
- Integration of secure cloud-based data storage.
- Comparison of prototype readings with validated medical instruments.

## ⚠️ Limitations

- GSR readings are affected by skin moisture, electrode placement, movement and environmental conditions.
- The stress index is an experimental algorithm-based estimate, not a clinically validated stress measurement.
- MAX30100 readings may be affected by finger movement and sensor contact.
- The prototype is intended for educational and experimental monitoring, not medical diagnosis or treatment.

## 🛠️ Technologies Used

- ESP32
- Embedded C/C++
- Arduino IDE
- GSR Sensor
- MAX30100 Pulse Oximeter
- Flutter
- Dart
- Bluetooth Low Energy (BLE)
- USB Communication

## 👨‍💻 Project Information

**Project Title:** Smart Stress and Physiological Health Monitoring System Using ESP32

**Project Domain:** Embedded Systems | IoT | Biomedical Electronics

**Controller:** ESP32

**Sensors:** GSR Sensor and MAX30100

**Mobile Application:** Self-Developed Flutter Application

**Programming Languages:** Embedded C/C++ and Dart

## 📜 Disclaimer

This project is developed for academic, educational and experimental purposes. The GSR-based stress index is an estimated physiological arousal indicator and is not a clinical stress diagnosis. Heart rate and SpO₂ readings obtained from the prototype are not intended to replace certified medical equipment or professional medical advice.

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub!# stress-monitoring-system-
