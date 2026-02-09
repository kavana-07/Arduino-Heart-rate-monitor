# Arduino Heart Rate Monitor ❤️

This project is an Arduino-based heart rate monitoring system that uses a pulse sensor to measure heartbeat signals and displays real-time BPM and waveform on an SSD1306 OLED display.

---

## 🛠 Components Used
- Arduino Uno
- Pulse Sensor
- SSD1306 OLED Display (128x64)
- Jumper wires

---

## ⚙️ Working Principle
The pulse sensor detects changes in blood flow and produces an analog signal. The Arduino reads this signal, plots a heartbeat waveform on the OLED display, and calculates the heart rate in Beats Per Minute (BPM) based on detected pulses.

---

## 📌 Features
- Real-time heart rate monitoring
- Heartbeat waveform visualization
- BPM calculation
- OLED display output
- Serial monitor output

---

## 🧠 Technologies Used
- Arduino (C/C++)
- I2C communication
- Adafruit SSD1306 & GFX libraries

---

## 🚀 How to Run
1. Connect the pulse sensor to Arduino (Signal → A0)
2. Connect OLED using I2C (SDA, SCL)
3. Install required libraries:
   - Adafruit GFX
   - Adafruit SSD1306
4. Upload the code to Arduino
5. View BPM and waveform on OLED display

---

## 🌱 Future Improvements
- Accurate BPM calculation using peak detection
- Noise filtering
- Mobile app integration
- Data logging

---

## 👩‍💻 Author
**Kavana Raghu**
