<div align="center">

# 🛡️ SafeZone
### IoT-Based Personal Safety & Emergency Response System

**A wearable safety solution paired with a mobile application for real-time monitoring, location tracking, motion analysis, and emergency assistance.**

![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C Sharp](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [IoT Safety Bracelet](#-iot-safety-bracelet)
- [Fall Detection & Motion Monitoring](#-fall-detection--motion-monitoring)
- [Geofencing & Location Tracking](#-geofencing--location-tracking)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [My Contributions](#-my-contributions)
- [Project Objective](#-project-objective)

---

## 🔍 Overview

**SafeZone** is an IoT-based personal safety and emergency response system developed to provide an additional layer of protection through a connected wearable bracelet and a mobile application.

The wearable device collects sensor readings and location information, while the mobile application receives and presents this data to support continuous safety monitoring. The system combines **real-time sensor monitoring, GPS tracking, geofencing, gyroscope-based motion analysis, and emergency alert functionality**.

The bracelet communicates with the mobile application through **Firebase Realtime Database**, while **AWS-hosted database services** are used for application data management.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| ❤️ Heart Rate Monitoring | Monitors heart-rate readings (BPM) received from the wearable bracelet. |
| 🌡️ Temperature Monitoring | Collects temperature readings from the bracelet's sensor. |
| 📍 Live Location Tracking | Uses GPS coordinates to monitor and display the user's location. |
| 🧭 Motion & Orientation Monitoring | Uses gyroscope-related readings to monitor movement and orientation. |
| 🚨 Fall Detection Support | Analyzes motion and orientation data to help identify potential fall incidents. |
| 🗺️ Google Maps Integration | Displays location information on an interactive map. |
| 🛑 Geofencing | Monitors whether the user moves beyond a configured safety boundary. |
| 🔘 Emergency Button | Allows the wearer to initiate an emergency event using the bracelet. |
| ⚠️ Emergency Notifications | Supports safety-related notifications and emergency alert functionality. |
| 🏙️ Crime-Zone Awareness | Includes crime-zone-related safety awareness functionality. |

---

## ⌚ IoT Safety Bracelet

The SafeZone wearable bracelet is designed to collect physical and location-related data and transmit it to the application's backend services.

### Bracelet Monitoring Capabilities

- **Heart Rate (BPM):** Collects the wearer's heart-rate readings.
- **Temperature:** Collects temperature readings through the connected sensor.
- **GPS Coordinates:** Provides latitude and longitude information for location tracking.
- **Gyroscope / Motion Sensor:** Captures movement and orientation-related readings.
- **Emergency Button:** Provides a physical input for initiating an emergency event.
- **Wireless Communication:** Sends collected bracelet data to Firebase Realtime Database.

The mobile application retrieves the bracelet data from Firebase and uses it for monitoring and relevant safety-related functionality.

---

## 🧭 Fall Detection & Motion Monitoring

SafeZone incorporates gyroscope and motion-related sensor readings to monitor changes in the wearer's movement and orientation.

By analyzing these readings, the system can identify unusual movement patterns that may indicate a potential fall. This functionality adds another layer to the bracelet's personal safety monitoring capabilities.

> **Note:** The system uses motion and orientation data as indicators for potential fall incidents. Actual fall-detection behavior depends on the implemented sensor logic and configured thresholds.

---

## 📍 Geofencing & Location Tracking

The application includes GPS-based location tracking and geofencing functionality.

- Retrieves location information using GPS coordinates.
- Displays location information through Google Maps integration.
- Supports a configurable geofence around a monitored area.
- Monitors whether the user moves outside the defined safety boundary.
- Supports location-related notifications and emergency alert functionality.

---

## 🏗️ System Architecture

SafeZone is composed of three main components:

1. **IoT Safety Bracelet** – Collects sensor readings, GPS information, motion/orientation data, and emergency-button input.
2. **Firebase Realtime Database** – Receives and stores live bracelet data for access by the mobile application.
3. **.NET MAUI Mobile Application** – Retrieves bracelet data, presents monitoring information, and provides location and safety-related functionality. AWS-hosted database services support application data management.

### Data Flow

```mermaid
flowchart TD
    A[IoT Safety Bracelet] --> B[Sensor & GPS Data]
    B --> C[Wireless Communication]
    C --> D[Firebase Realtime Database]
    D --> E[.NET MAUI Mobile Application]
    E --> F[Live Monitoring & Data Display]
    E --> G[GPS & Google Maps]
    E --> H[Geofencing]
    E --> I[Motion Analysis & Fall Detection]
    E --> J[Emergency Alert Functionality]
    K[AWS-Hosted Database Services] <--> E
```

---

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Mobile Development | .NET MAUI |
| Programming Language | C# |
| UI Development | XAML |
| Application Architecture | MVVM |
| Real-Time Data | Firebase Realtime Database |
| Cloud / Database Services | AWS-hosted database services |
| Location Services | GPS |
| Maps | Google Maps |
| Wearable Sensors | Heart-rate, temperature, GPS, gyroscope / motion sensors |
| Communication | Wi-Fi / wireless communication |
| IDE | Visual Studio |

---

## 👨‍💻 Contributions by Saqib Shehzad

I contributed to the development of the SafeZone mobile application and the software functionality of its IoT safety bracelet.

My key responsibilities included:

- Developed software functionality for the IoT bracelet and worked on integrating its sensor data with the mobile application.
- Implemented wireless data communication between the bracelet and Firebase Realtime Database.
- Integrated real-time bracelet readings, including **BPM, temperature, GPS coordinates, gyroscope/orientation values, and emergency-button status**.
- Worked on gyroscope-based motion monitoring and the logic used to identify potential fall incidents.
- Implemented Firebase integration in the .NET MAUI application to retrieve and process live bracelet data.
- Developed the mobile application's user interface using **.NET MAUI and XAML**.
- Worked on GPS-based location tracking and **Google Maps integration**.
- Implemented geofencing functionality to monitor movement beyond a configured safety boundary.
- Worked on location-related notifications and emergency alert functionality.
- Integrated the application with AWS-hosted database services for application data management.
- Contributed to crime-zone awareness and related safety features within the application.

---

## 🎯 Project Objective

The objective of SafeZone is to provide an additional layer of personal safety by combining a connected wearable device with a mobile application.

Through real-time sensor monitoring, motion analysis, GPS tracking, geofencing, and emergency alert functionality, SafeZone aims to help users and their designated contacts respond more effectively to potentially unsafe situations.

---

<div align="center">

**SafeZone — Smart Monitoring. Safer Living.**

*Final Year Project (FYP)*

</div>
