# Ambulance Lane Control System (ALCS)

A prototype traffic management system designed to prioritize emergency vehicles at signalized intersections using RFID technology.

**Project Status:** Completed (Student Project)

## ⚡ How It Works
The system automatically detects approaching ambulances and clears the traffic lane to minimize delay.
* **Detection:** An **Arduino Nano** equipped with an RFID reader detects the tag on the emergency vehicle.
* **Control:** It sends a signal to the **Arduino Mega** (Master Controller), which overrides the normal traffic cycle.
* **Safety:** Ultrasonic sensors monitor traffic density to ensure the lane is clear before and after the priority phase.

## 📂 Technical Details
* **Controllers:** Arduino Mega 2560 (Main) & Arduino Nano (Sensor Node).
* **Sensors:** MFRC522 (RFID) & HC-SR04 (Ultrasonic).
* **Communication:** UART (Serial) interface between the detection node and the main controller.
* **Logic:** Custom C++ state machine with interrupt-based priority handling.

## 🛠 Team & Credits
This project was developed as a team collaboration for our engineering coursework.
* **Hardware & Model:** [Friend's Name] - Construction of the physical intersection model.
* **System Integration & Code:** [Your Name] - Developed the control logic, sensor interfacing, and inter-board communication.

## 📸 Project Visuals
*(Prototype images credited to the hardware team)*
![Prototype View](Images/IMG_6265.jpg)