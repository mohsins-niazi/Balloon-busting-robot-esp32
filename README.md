# Balloon Busting Robot - Namal Tech Expo 2026 🎈🤖

A wireless, multi-motor combat/utility robot designed and built for the Namal Tech Expo 2026 at Namal University Mianwali. The robot utilizes an ESP32 microcontroller to handle movement and a dedicated high-speed rotating weapon mechanism to pop targets.

## ⚙️ System Specifications & Hardware Components
* **Microcontroller:** ESP32 (Handles wireless communication and PWM motor control)
* **Drive Train:** 4x DC Motors with high-traction wheels
* **Motor Drivers:** 2x H-Bridge Motor Drivers (e.g., L298N or L293D)
* **Weapon System:** 1x Dedicated DC motor spinning a rigid, high-velocity rotating straw mechanism
* **Chassis:** Lightweight custom-built mobile platform



## ⚡ Isolated Power Management Architecture
To prevent voltage drops, motor noise, and ESP32 brownouts, the power system is isolated into two distinct battery banks:
1. **Drive & Logic Power:** 3x 3.7V DC Lithium-Ion cells powering the motor drivers and movement system.
2. **Weapon Power:** 2x Separate 3.7V DC cells dedicated entirely to the rotating straw motor to ensure maximum rotational speed and torque.


## 🎯 Key Learning Outcomes
* **Wireless Control & IoT:** Implementing remote communication protocols via ESP32.
* **Motor Control & Kinematics:** Managing multi-directional differential drive steering.
* **Power Isolation:** Designing split-bus power systems to isolate high-current inductive loads from logic circuits.
* **Hardware Integration:** Merging mechanical chassis design with embedded firmware.


## 🚀 How to Run the Code
1. Open the `Firmware/` folder in the Arduino IDE or PlatformIO.
2. Install the necessary ESP32 board packages and wireless libraries (e.g., Bluepad32, ESP-NOW, or WebServer depending on your control method).
3. Connect your ESP32, select the correct COM port, and click **Upload**.



