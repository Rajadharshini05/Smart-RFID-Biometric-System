# Smart-RFID-Biometric-System
# Smart RFID and Biometric Vehicle Ignition with Emergency Rescue System

## 📌 About
A dual-authentication vehicle ignition system using RFID and fingerprint 
biometrics. Published at IEEE ICIMA-2026 International Conference.

## 🔧 Components Used
- Arduino Uno
- MFRC522 RFID Module + RFID Tags
- AS608 Fingerprint Sensor
- SIM800L GSM Module
- I2C LCD Display
- Relay Module
- Buzzer
- Vibration Sensor
- SOS Button
- DC Motor

## ⚙️ How It Works
1. User scans RFID tag
2. If authorized → fingerprint scan
3. Both matched → relay activates (vehicle starts)
4. Unauthorized access → buzzer + GSM alert sent
5. Vibration detected → emergency SMS to owner

## 🛠️ Software & Libraries
- Arduino IDE
- MFRC522 Library
- Adafruit Fingerprint Library
- LiquidCrystal I2C Library
- SoftwareSerial Library

## 🏆 Achievement
Presented at IEEE ICIMA-2026 International Conference
