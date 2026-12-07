# ✍️ CNC-XY-NeuroWriter

> A CNC-based X-Y writing machine developed using stepper motors, motor drivers and microcontroller-based control.

![Project banner](https://drive.google.com/file/d/1PbNK8b-s0gFQW0UfoMWikSevnUqjYDH_/view?usp=drivesdk)

![Platform](https://img.shields.io/badge/Platform-Arduino%20Uno-00979D?logo=arduino&logoColor=white)
![Firmware](https://img.shields.io/badge/Firmware-GRBL-blue)
![Motion](https://img.shields.io/badge/Motion-NEMA17%20Steppers-orange)
![Status](https://img.shields.io/badge/Status-Working-brightgreen)

---

## 🚀 Overview

NeuroWriter is a two-axis CNC pen plotter built for the **Semiconductor Seminar** at SRM Institute of Science and Technology. It reads G-code, moves a pen across the page with stepper-motor precision, and lifts or lowers it with a servo, so it can write text and draw line art automatically.

**Link to semiconductors:** [ADD ONE OR TWO SENTENCES, for example how the microcontroller, motor drivers and transistors inside this machine are all semiconductor devices working together.]

## 🎬 Demo

▶️ Full video: [Watch the machine in action](https://drive.google.com/file/d/1vt9gOrgNxxnC7lESOfQpkwhSv2V67nHb/view?usp=drivesdk)

▶️ Full video: [https://drive.google.com/file/d/1FVIDw9i4wTrwyJRXIYxlsE3W1ZcL3eZl/view?usp=drivesdk]

## ✨ Features

- Automatic writing and drawing from G-code
- Precise X-Y motion using NEMA17 stepper motors
- Servo-controlled pen lift (SG90)
- Runs on standard GRBL firmware, compatible with common G-code senders
- Built from affordable, widely available parts

## 🧰 Hardware

| Component | Purpose |
|---|---|
| Arduino Uno | Main microcontroller running GRBL |
| CNC Shield V3 | Stepper driver interface |
| NEMA17 stepper motors | X and Y axis motion |
| SG90 servo | Pen up / pen down |
| [Motor drivers, e.g. A4988 / DRV8825] | Motor current control |
| [Power supply] | Motor and board power |
| [Frame, rails, pen holder] | Mechanical structure |

## 🔌 How It Works

```
Text / Drawing → G-code → G-code sender (PC) → Arduino + GRBL → Motor drivers → X/Y motion + Servo pen lift → Ink on paper
```

1. A design or text is converted into G-code.
2. A G-code sender streams the commands to the Arduino over USB.
3. GRBL turns each command into precise stepper pulses.
4. The servo lifts and lowers the pen between strokes.

## 📁 Repository Structure

```
CNC-XY-NeuroWriter/
├── circuit-diagram/   Wiring and
circuit connections
├── documentation/     Reports,
seminar material and notes
├── images/            Photos and demo
media
├── source-code/       GRBL configuration and sample G-code
└── README.md
```

## 🛠️ Getting Started

### Requirements
- Arduino IDE
- GRBL library
- A G-code sender (e.g. Universal G-code Sender)
- A vector tool such as Inkscape

### Setup
1. Flash GRBL onto the Arduino Uno (see `source-code/`).
2. Wire the CNC Shield, drivers, motors and servo as shown in `circuit-diagram/`.
3. Configure GRBL settings for your steps per mm and speeds.
4. Connect the machine to your PC and load a G-code file.
5. Home the machine, set the pen height, and press start.

## 📚 Documentation

Detailed notes and seminar material are in the [`documentation`](documentation/) folder.

## 🔮 Future Improvements

- [ ] Wireless control over Wi-Fi or Bluetooth
- [ ] Automatic text-to-G-code interface
- [ ] Larger writing area
- [ ] Multi-colour pen changer

## 👤 Author

**Aditya Ranjan** — BTech CSE, SRM Institute of Science and Technology
Maker brand: **AR-Tech**

🔗 [GitHub](https://github.com/aditya-ranjan-Tech) · 
[LinkedIn](Check out ADITYA RANJAN’s profile on LinkedIn https://in.linkedin.com/in/aditya-ranjan-6770a9440)

## 📄 License

Released under the MIT License.

---

⭐ If you like this project, please star the repository!
