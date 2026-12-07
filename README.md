✍️ CNC-XY-NeuroWriter

«A CNC-based X-Y writing machine developed using stepper motors, motor drivers and microcontroller-based control.»

""Project Banner" (images/cnc-banner.jpg)" (https://drive.google.com/file/d/1PbNK8b-s0gFQW0UfoMWikSevnUqjYDH_/view)

"Platform" (https://img.shields.io/badge/Platform-Arduino%20Uno-00979D?logo=arduino&logoColor=white)
"Firmware" (https://img.shields.io/badge/Firmware-GRBL-blue)
"Motion" (https://img.shields.io/badge/Motion-NEMA17%20Steppers-orange)
"Status" (https://img.shields.io/badge/Status-Working-brightgreen)

---

🚀 Overview

NeuroWriter is a two-axis CNC pen plotter developed for the Semiconductor Seminar at SRM Institute of Science and Technology. It uses G-code instructions to control stepper-motor movement along the X and Y axes, while a servo mechanism lifts and lowers the pen to write text and draw designs automatically.

🔬 Connection to Semiconductors

This project demonstrates the practical application of semiconductor technology in engineering systems. The Arduino Uno uses a semiconductor microcontroller to process instructions, while motor-driver integrated circuits and transistor-based switching control the electrical power supplied to the motors. These semiconductor devices work together to convert programmed instructions into physical movement.

🎬 Demo

▶️ Project Demonstration 1: "Watch the machine in action" (https://drive.google.com/file/d/1vt9gOrgNxxnC7lESOfQpkwhSv2V67nHb/view)

▶️ Project Demonstration 2: "Watch additional project footage" (https://drive.google.com/file/d/1FVIDw9i4wTrwyJRXIYxlsE3W1ZcL3eZl/view)

📸 Project Photographs: "View the CNC NeuroWriter photo" (https://drive.google.com/file/d/1PbNK8b-s0gFQW0UfoMWikSevnUqjYDH_/view)

---

✨ Features

- Automatic writing and drawing using G-code instructions
- Controlled X-Y movement using NEMA17 stepper motors
- Servo-controlled pen lifting mechanism (SG90)
- Arduino Uno-based control using GRBL firmware
- Compatible with supported G-code sender software
- Built using affordable and widely available components

🧰 Hardware

Component| Purpose
Arduino Uno| Main microcontroller running GRBL
CNC Shield V3| Stepper motor driver interface
NEMA17 Stepper Motors| X and Y axis movement
SG90 Servo Motor| Pen up / pen down mechanism
Stepper Motor Drivers| Motor current and movement control
Power Supply| Electrical power for the system
Mechanical Frame and Rails| Structural support and axis movement
Pen Holder| Holds the writing instrument

Refer to the circuit diagram and project documentation for actual wiring and component specifications.

🔌 How It Works

Text / Drawing
      ↓
 G-code Generation
      ↓
 G-code Sender (PC)
      ↓
 Arduino Uno + GRBL
      ↓
 CNC Shield + Motor Drivers
      ↓
 X-Y Stepper Motor Movement
      ↓
 Servo-Controlled Pen Movement
      ↓
 Automated Writing / Drawing

Working Process

1. Text or a drawing is converted into G-code instructions.
2. A compatible G-code sender transmits the commands to the Arduino Uno through USB.
3. GRBL processes the commands and generates stepper motor control signals.
4. The motor drivers control the X and Y axis stepper motors.
5. The servo mechanism lifts and lowers the pen during writing operations.
6. The machine produces the required writing or drawing on paper.

📁 Repository Structure

CNC-XY-NeuroWriter/
│
├── circuit-diagram/
│   ├── README.md
│   └── Circuit diagrams and wiring files
│
├── documentation/
│   ├── README.md
│   └── Technical documentation and reports
│
├── images/
│   ├── README.md
│   └── Project photographs and banner
│
├── source-code/
│   ├── README.md
│   └── Source code and sample G-code
│
└── README.md

🛠️ Getting Started

Requirements

- Arduino Uno
- CNC Shield V3 and compatible stepper drivers
- NEMA17 stepper motors
- SG90 servo motor
- Arduino IDE
- GRBL firmware
- Compatible G-code sender software
- G-code files generated using a suitable design tool

Setup

1. Install the appropriate GRBL firmware on the Arduino Uno.
2. Connect the CNC Shield, stepper drivers, motors and servo according to the circuit diagram.
3. Configure the GRBL settings according to the machine's mechanical and motor specifications.
4. Connect the Arduino Uno to a computer using USB.
5. Load the G-code file through compatible sender software.
6. Set the machine's working position and pen height.
7. Start the writing or drawing operation.

Follow the uploaded circuit diagram and documentation for the actual hardware configuration and firmware setup.

📚 Documentation

The repository contains supporting project materials:

- Circuit Diagram: Hardware connections and wiring details.
- Documentation: Project overview, technical details and supporting reports.
- Images: Project photographs and build images.
- Source Code: Available code and related files.

🏆 Recognition

Best Project / Working Model – Techknow 2026

Recognised for the CNC X-Y NeuroWriter working model.

🔮 Future Improvements

- [ ] Wireless control using Wi-Fi or Bluetooth
- [ ] Automatic text-to-G-code generation interface
- [ ] Larger writing area
- [ ] Multi-colour pen-changing mechanism
- [ ] Improved motion accuracy and automation

👤 Author

Aditya Ranjan

B.Tech Computer Science and Engineering
SRM Institute of Science and Technology

Maker Brand: AR-Tech

🔗 "GitHub Profile" (https://github.com/aditya-ranjan-Tech)
🔗 "LinkedIn Profile" (https://in.linkedin.com/in/aditya-ranjan-6770a9440)

---

⭐ If you find this project interesting, consider starring the repository!
