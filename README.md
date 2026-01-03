
# Bluetooth Controlled Robotic Car using LPC2129

## Project Overview
This project implements a **Bluetooth-controlled robotic car** using the **LPC2129 (ARM7TDMI-S)** microcontroller. The robot receives movement and speed commands wirelessly through a Bluetooth module. **PWM (Pulse Width Modulation)** is used to increase and decrease motor speed smoothly in real time.

The project demonstrates embedded firmware development, wireless communication, and motor control using low-level hardware interfacing.

---

## Key Features
- Bluetooth-based wireless control
- Forward, backward, left, and right movement
- Speed increase and decrease using PWM
- Smooth motor control through duty cycle variation
- Real-time embedded control using ARM7 LPC2129

---

## Hardware Components
- LPC2129 (ARM7TDMI-S) Microcontroller  
- Bluetooth Module (HC-05 / HC-06)  
- DC Motors  
- Motor Driver (L293D / L298)  
- Robotic Chassis  
- Power Supply  

---

## Software & Tools
- Embedded C
- Keil uVision / ARM GCC
- Flash Magic
- Serial Bluetooth Terminal (Android App)

---

## Communication Details
- **Bluetooth Communication:** UART
- **Motor Speed Control:** PWM
- **Direction Control:** GPIO

---

## PWM Speed Control
Motor speed is controlled by varying the PWM duty cycle:
- Low duty cycle → Low speed
- High duty cycle → High speed  
Bluetooth commands dynamically update the PWM value to increase or decrease speed while the robot is running.

---

## Applications
- Embedded systems learning
- Robotics and automation
- Wireless motor control
- ARM7 microcontroller projects

---

## Author
**Neethimani R**  
Email: neethimani03@gmail.com  

---


