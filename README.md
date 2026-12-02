# medisafe-iot-drug-detector

medisafe iot drug detector is a prototype model which detects the outdated vaccine or medical syrup by identifying the gas released by the medicine to protect the people from defective vaccines.

## 🎥 Demo Video - Working Proof

<video width="100%" controls>
  <source src="demo video.mp4" type="video/mp4">
</video>

<video width="100%" controls>
  <source src="WhatsApp Video 2026-12-02 at 5.20.49 AM.mp4" type="video/mp4">
</video>

## 📸 Hardware Photos - Live Working

### Photo 1 - Full Setup with Arduino UNO
![Full Setup](20261202_180420.jpg)

### Photo 2 - OLED Display - Liver OK, Brain OK, Heart OK
![OLED Display](20261202_181749.jpg)

## 🛠 Components Used
- Arduino UNO R3
- MAX30102 - Heart Rate & SpO2 Sensor
- MPU6050 - Fall Detection
- MQ-135 - Air Quality / Gas Sensor
- 0.96" OLED Display
- Buzzer & LED for Alerts

## ✨ Features
- Real-time Heart Rate & SpO2 Monitoring
- Fall Detection using MPU6050
- Air Quality / Gas Detection using MQ-135
- Organ Health Status Display on OLED
- Fail-Safe Design - System continues even if one sensor disconnects
- Buzzer & LED Alert System

## 🚀 How it Works
1. Sensors collect heart rate, SpO2, motion and air quality data
2. Arduino processes data and checks safety thresholds
3. OLED displays Liver, Brain, Heart status
4. If abnormal value detected, Buzzer + LED alert is triggered
