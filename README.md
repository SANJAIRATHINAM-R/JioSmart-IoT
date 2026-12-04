# 🚀 JioSmart – Portable IoT Internet Monitoring System

<p align="center">
  <strong>Learn. Build. Monitor. Improve.</strong>
  <br>
  An ESP32-S3 based portable network monitoring project.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32--S3-blue?style=for-the-badge" alt="ESP32-S3">
  <img src="https://img.shields.io/badge/Framework-Arduino-00979D?style=for-the-badge" alt="Arduino">
  <img src="https://img.shields.io/badge/Language-C%2B%2B-orange?style=for-the-badge" alt="C++">
  <img src="https://img.shields.io/badge/Connectivity-Wi--Fi-green?style=for-the-badge" alt="Wi-Fi">
  <img src="https://img.shields.io/badge/Status-In%20Development-yellow?style=for-the-badge" alt="In Development">
</p>

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Project Motivation](#-project-motivation)
4. [Project Objectives](#-project-objectives)
5. [Proposed Solution](#-proposed-solution)
6. [System Architecture](#-system-architecture)
7. [Hardware Requirements](#-hardware-requirements)
8. [Software and Technologies](#-software-and-technologies)
9. [Hardware Connections](#-hardware-connections)
10. [Working Principle](#-working-principle)
11. [Current Features](#-current-features)
12. [Development and Implementation](#-development-and-implementation)
13. [How to Install and Run](#-how-to-install-and-run)
14. [Portable Power System](#-portable-power-system)
15. [Testing and Initial Results](#-testing-and-initial-results)
16. [Technical Limitations](#-technical-limitations)
17. [Future Development Roadmap](#-future-development-roadmap)
18. [Development Blog](#-development-blog)
19. [Learning Outcomes](#-learning-outcomes)
20. [Project Applications](#-project-applications)
21. [Contributing](#-contributing)
22. [Developer](#-developer)

---

## 📖 Project Overview

**JioSmart** is an experimental Internet of Things (IoT) project designed to explore portable internet connectivity monitoring using an ESP32-S3 microcontroller.

The project was inspired by a real-world connectivity problem: inconsistent mobile internet performance inside a hostel room.

The initial idea was to investigate how internet connectivity could be monitored, how the best hotspot position could be identified, and how a portable electronic device could provide useful network information.

JioSmart uses an ESP32-S3 development board connected to an I2C LCD display. The ESP32 connects to an iPhone personal hotspot and monitors the Wi-Fi connection.

The project is being developed step by step, starting with basic Wi-Fi connectivity and signal-strength monitoring, with plans to introduce internet availability checks, latency measurement, packet-loss analysis, and a network monitoring dashboard.

The ultimate goal is to develop a compact, portable, and intelligent network monitoring system using affordable IoT hardware.

## 🎯 Problem Statement

Mobile internet connectivity can vary significantly depending on the physical environment.

In hostel rooms, buildings, and indoor locations, users may experience:

- Weak or inconsistent mobile network reception.
- Different internet performance in different room locations.
- Connectivity drops.
- Unpredictable network performance.
- Difficulty identifying a suitable location for the mobile hotspot.

Users often have no simple way to observe the connection quality of the Wi-Fi device connected to their mobile hotspot.

JioSmart explores a low-cost method of monitoring that connection and collecting useful network information.

## 💡 Project Motivation

This project started from a practical experiment.

I noticed that my Jio mobile internet connection performed differently depending on where I placed my iPhone.

The connection was better near the window than in some other parts of my hostel room.

Instead of purchasing additional networking equipment immediately, I decided to experiment with an ESP32-S3 and an LCD display.

My idea was to build a small device that could:

- Connect to my iPhone hotspot.
- Monitor Wi-Fi signal strength.
- Display connection status.
- Operate independently using a power bank.
- Help investigate better hotspot placement.
- Eventually measure actual internet performance.

This project is also an opportunity to gain practical experience in IoT, embedded programming, Wi-Fi networking, and hardware troubleshooting.

## 🎯 Project Objectives

The major objectives of JioSmart are:

1. Develop an IoT-based network monitoring prototype.
2. Establish Wi-Fi communication between an ESP32-S3 and a mobile hotspot.
3. Display network status using an I2C LCD.
4. Monitor Wi-Fi signal strength using RSSI.
5. Develop a portable system powered by a USB power bank.
6. Explore internet availability and network performance monitoring.
7. Investigate hotspot placement and connectivity variations.
8. Build a foundation for an intelligent network monitoring dashboard.

## 🛠️ Proposed Solution

JioSmart uses an ESP32-S3 as its main processing unit.

The iPhone acts as the internet source through its personal hotspot. The ESP32-S3 connects to that hotspot in Wi-Fi Station mode.

Once connected, the ESP32 can obtain information about its Wi-Fi connection, including the received signal strength indicator (RSSI).

The LCD provides a simple interface to display the connection information.

The prototype can be powered independently using a USB power bank, allowing it to operate without a continuous laptop connection.

Future versions will introduce additional network tests to distinguish between a strong Wi-Fi connection and actual internet performance.

## 🏗️ System Architecture

### Current system architecture

```text
             JIO MOBILE NETWORK
                     |
                     |
                     v
              IPHONE WITH JIO SIM
                     |
                     |
               PERSONAL HOTSPOT
                     |
                     |
                WI-FI CONNECTION
                     |
                     v
              ESP32-S3 MODULE
                     |
              +------+------+
              |             |
              v             v
         WI-FI STATUS      RSSI
              |             |
              +------+------+
                     |
                     v
                 I2C LCD
                     |
                     v
             NETWORK DISPLAY
```

### Power architecture

```text
          USB POWER BANK
                 |
                 v
             ESP32-S3
                 |
                 +------> LCD DISPLAY
                 |
                 +------> WI-FI MONITORING
```

### Future proposed architecture

```text
             MOBILE INTERNET
                    |
                    v
               IPHONE HOTSPOT
                    |
                    v
                ESP32-S3
                    |
          +---------+---------+
          |         |         |
          v         v         v
        RSSI      LATENCY   PACKET LOSS
          |         |         |
          +---------+---------+
                    |
                    v
              DATA ANALYSIS
                    |
                    v
             MONITORING DASHBOARD
```

*The future architecture represents planned features, not all currently implemented functionality.*

## 🔩 Hardware Requirements

The following components are used in the initial prototype.

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32-S3 Development Board | 1 | Main controller |
| I2C LCD 16×2 | 1 | Network information display |
| Jumper Wires | As required | Hardware connections |
| USB-C Cable | 1 | Programming and power |
| USB Power Bank | 1 | Portable power |
| iPhone with Jio SIM | 1 | Mobile internet and hotspot |
| Windows Laptop | 1 | Development and programming |
| I2C Level Shifter (optional) | 1 | Only needed if the LCD is powered from 5V |

### 1. ESP32-S3 Development Board

The ESP32-S3 is the main controller of JioSmart.

It provides Wi-Fi connectivity and processing capabilities for the monitoring application.

Its Wi-Fi Station mode allows it to connect to an external access point, such as a mobile hotspot.

### 2. I2C LCD Display

The LCD is used to display information from the ESP32.

It provides a simple way to observe connection status and signal measurements without continuously opening the Arduino Serial Monitor.

### 3. USB Power Bank

The power bank provides a portable power source.

After uploading firmware through Arduino IDE, the ESP32 can operate without remaining connected to the laptop.

### 4. iPhone Hotspot

The iPhone provides the Wi-Fi access point.

The Jio SIM supplies the mobile internet connection, while the personal hotspot shares that connection with the ESP32.

## 💻 Software and Technologies

| Technology | Usage |
|---|---|
| Arduino IDE | Firmware development and uploading |
| C/C++ | Embedded programming |
| ESP32 Arduino Core | ESP32 development framework |
| WiFi.h | Wi-Fi connection and monitoring |
| Wire.h | I2C communication |
| LiquidCrystal_I2C | LCD control |
| Serial Monitor | Debugging and testing |

### Development environment

- Operating System: Windows
- Development Environment: Arduino IDE
- Board: ESP32S3 Dev Module
- Serial communication: USB
- I2C Address: 0x27

## 🔌 Hardware Connections

The LCD uses I2C communication to communicate with the ESP32-S3.

### LCD to ESP32-S3 wiring

| LCD Pin | ESP32-S3 Pin | Notes |
|---|---|---|
| GND | GND | Common ground |
| VCC | 3V3 *or* 5V | See the power options below |
| SDA | GPIO 6 | I2C data |
| SCL | GPIO 7 | I2C clock |

<p align="center">
  <img src="assets/wiring-diagram.svg" alt="JioSmart wiring diagram: I2C LCD connected to ESP32-S3 using GPIO 6 (SDA) and GPIO 7 (SCL)" width="720">
</p>

### Reference simulation

The image below is a reference simulation of an ESP32-S3 with an I2C LCD (image source: CSDN, @人才程序员).

> **Note:** This reference uses GPIO 21 (SDA) and GPIO 20 (SCL). JioSmart uses **GPIO 6 (SDA) and GPIO 7 (SCL)**, as shown in the diagram above, because GPIO 19/20 are the ESP32-S3 USB pins.

<p align="center">
  <img src="assets/reference-wiring-simulation.png" alt="Reference simulation of an ESP32-S3 connected to an I2C LCD (different pins from JioSmart)" width="720">
</p>

### I2C Configuration

```cpp
Wire.begin(6, 7);                      // SDA = GPIO 6, SCL = GPIO 7
LiquidCrystal_I2C lcd(0x27, 16, 2);    // address detected by I2C scanner
```

The first parameter of `Wire.begin()` is SDA and the second is SCL.

The I2C address detected during the hardware test was `0x27`.

> **Pin choice:** GPIO 19 and GPIO 20 are the ESP32-S3's native USB D- / D+ pins.
> They are avoided here so USB upload and serial are not disturbed.

### ⚠️ Voltage and logic-level note (3.3V vs 5V)

The ESP32-S3 GPIO pins run at **3.3V logic and are not 5V tolerant**.
Most I2C LCD backpacks (PCF8574) have pull-up resistors on SDA and SCL
that connect to the LCD's VCC. This leads to two options:

| Option | How | Trade-off |
|---|---|---|
| **A. Power the LCD from 3.3V** (used in this prototype) | VCC → 3V3 | Safe for the GPIO pins. The display may look dim, and the contrast potentiometer on the backpack usually needs adjusting. |
| **B. Power the LCD from 5V** | VCC → 5V, and add a bidirectional I2C level shifter between the LCD and GPIO 6/7 | Brighter, clearer display. Needs an extra component. Without a level shifter, the pull-ups raise SDA/SCL to 5V and can damage the ESP32-S3. |

Never connect an LCD backpack to 5V and wire SDA/SCL directly to the ESP32-S3
without checking where its pull-up resistors are connected.

If the LCD stays blank at 3.3V, adjust the contrast potentiometer first,
then run an I2C scanner to confirm the address before suspecting the wiring.

## ⚙️ Working Principle

JioSmart operates through a series of basic steps.

### Step 1: Power Initialization

The ESP32-S3 starts when power is supplied through USB.

The firmware initializes the required hardware interfaces.

### Step 2: LCD Initialization

The firmware initializes I2C communication and starts the LCD display.

The LCD becomes the primary interface for displaying system information.

### Step 3: Wi-Fi Initialization

The ESP32-S3 enables its Wi-Fi interface and searches for the configured hotspot.

### Step 4: Hotspot Connection

The ESP32-S3 attempts to connect to the iPhone personal hotspot using the configured network credentials.

### Step 5: Signal Strength Monitoring

After establishing a Wi-Fi connection, the ESP32 reads RSSI information.

RSSI is measured in dBm.

It provides an indication of the Wi-Fi signal received by the ESP32 from the hotspot.

### Step 6: Display Information

The measured connection information can be displayed on the LCD.

### Step 7: Portable Operation

The device can run from a USB power bank after its firmware has been uploaded.

## 📟 Current Features

The initial JioSmart prototype has achieved the following:

- [x] ESP32-S3 board configuration in Arduino IDE.
- [x] Initial firmware compilation and upload.
- [x] I2C communication testing.
- [x] LCD detection at I2C address 0x27.
- [x] LCD display integration.
- [x] Wi-Fi hotspot connection.
- [x] Initial Wi-Fi RSSI measurement.
- [x] Basic system status output.
- [x] Portable power-bank operation testing.

The project is still under development. More advanced network diagnostics are planned for upcoming versions.

## 🧪 Development and Implementation

The project was developed through multiple practical experiments.

### Phase 1 – Initial ESP32-S3 Setup

The first step was configuring the ESP32-S3 in Arduino IDE.

The board was selected as ESP32S3 Dev Module, and the correct serial port was used to upload the initial firmware.

The initial test confirmed that the board could be programmed successfully.

### Phase 2 – LCD Integration

The I2C LCD was connected to the ESP32-S3 using GPIO 6 and GPIO 7.

An I2C scanner was used to identify the display address.

The detected address was `0x27`.

After adjusting the LCD contrast, the display became readable.

### Phase 3 – Wi-Fi Connectivity

The ESP32-S3 was configured to connect to the iPhone personal hotspot.

The Wi-Fi connection was tested through the Arduino Serial Monitor.

The first successful connection confirmed that the ESP32 could communicate with the hotspot.

### Phase 4 – RSSI Monitoring

The project was extended to observe Wi-Fi signal strength.

During an initial test, the ESP32 reported approximately -20 dBm.

This was a strong Wi-Fi signal reading between the ESP32 and the iPhone hotspot at that test location.

### Phase 5 – Portable Power

A USB power bank was introduced as the portable power source.

The objective is to allow JioSmart to operate independently after firmware installation.

### Phase 6 – Future Network Diagnostics

The next development stage will focus on testing internet reachability, latency, packet loss, and connection stability.

## 🚀 How to Install and Run

### Requirements

Before starting, install:

1. Arduino IDE.
2. ESP32 board support package.
3. LiquidCrystal_I2C library.
4. USB data cable.
5. ESP32-S3 development board.

### Step 1: Clone the Repository

```bash
git clone https://github.com/SANJAIRATHINAM-R/JioSmart-IoT.git
```

### Step 2: Open the Project

Open Arduino IDE and load:

```text
firmware/JioSmart.ino
```

### Step 3: Install Required Libraries

Install the following libraries using Arduino IDE Library Manager:

- LiquidCrystal_I2C
- Wire (included with the Arduino framework)
- WiFi (provided by the ESP32 Arduino core)

### Step 4: Configure Wi-Fi Credentials

Open the firmware and enter your own hotspot credentials locally.

Example:

```cpp
const char* ssid = "YOUR_HOTSPOT_NAME";
const char* password = "YOUR_HOTSPOT_PASSWORD";
```

Never upload real Wi-Fi passwords or private credentials to a public GitHub repository.

### Step 5: Select the Board

In Arduino IDE:

```text
Tools → Board → ESP32 Arduino → ESP32S3 Dev Module
```

Select the correct COM port:

```text
Tools → Port → Your ESP32 COM Port
```

### Step 6: Upload Firmware

Click the Upload button in Arduino IDE.

Wait until the upload process finishes.

If the board remains at Connecting, use the BOOT button according to the board's upload procedure.

### Step 7: Verify the Output

Open Serial Monitor and select the baud rate configured in your firmware.

Check the connection messages and LCD output.

### Step 8: Portable Operation

Disconnect the programming cable from the laptop and connect the ESP32-S3 to a suitable USB power bank.

The uploaded firmware should start automatically when the board receives power.

## 🔋 Portable Power System

Portability is one of the main design goals of JioSmart.

The ESP32-S3 can receive power through its USB connection.

This allows the device to operate using a USB power bank after programming.

### Portable connection

```text
        USB POWER BANK
               |
               v
          USB-C CABLE
               |
               v
           ESP32-S3
               |
               v
           I2C LCD
```

### Advantages

- No continuous laptop connection required.
- Easy to move between locations.
- Useful for comparing Wi-Fi signal measurements.
- Suitable for portable connectivity experiments.

Actual battery runtime depends on the power bank, ESP32 board, LCD backlight, Wi-Fi activity, and power-conversion losses.

## 📊 Testing and Initial Results

The following results were observed during the initial development.

| Test | Result |
|---|---|
| ESP32-S3 firmware upload | Successful |
| I2C device scan | Address 0x27 detected |
| LCD integration | Working |
| iPhone hotspot connection | Successful |
| Initial RSSI measurement | Approximately -20 dBm |
| USB power-bank operation | Tested |

### Understanding RSSI

RSSI stands for Received Signal Strength Indicator.

It indicates the received Wi-Fi signal level.

RSSI values are usually negative in dBm. A value closer to zero generally indicates a stronger received signal.

Indicative interpretation:

| RSSI | General interpretation |
|---:|---|
| -30 dBm | Extremely strong |
| -50 dBm | Very strong |
| -60 dBm | Good |
| -70 dBm | Weaker |
| -80 dBm | Very weak |

These are approximate guidelines, not guaranteed performance categories.

**Important:** A strong Wi-Fi RSSI does not automatically mean fast internet. Mobile network reception, network congestion, data availability, latency, and other factors also influence actual internet performance.

## ⚠️ Technical Limitations

JioSmart is currently a Wi-Fi monitoring prototype, not a cellular signal booster.

It is important to understand the difference:

- The iPhone receives cellular connectivity from the Jio mobile network.
- The iPhone shares its internet through a Wi-Fi hotspot.
- The ESP32-S3 measures the Wi-Fi connection between itself and the iPhone.
- The ESP32-S3 does not directly measure or amplify the iPhone's cellular signal.

A better Wi-Fi connection between the iPhone and ESP32 does not necessarily increase the speed of the underlying mobile internet connection.

The project will investigate better connectivity monitoring and internet distribution rather than claim unsupported cellular amplification.

## 🗺️ Future Development Roadmap

JioSmart will be developed in stages.

### Version 1 – Basic IoT Monitoring

- [x] ESP32-S3 initialization.
- [x] LCD integration.
- [x] Wi-Fi hotspot connection.
- [x] RSSI measurement.
- [x] Initial portable operation.

### Version 2 – Internet Diagnostics

- [ ] Internet reachability checking.
- [ ] Network latency measurement.
- [ ] Packet-loss measurement.
- [ ] Connection uptime tracking.
- [ ] Disconnection detection.

### Version 3 – Hotspot Position Optimization

- [ ] Record RSSI at different room locations.
- [ ] Compare Wi-Fi signal measurements.
- [ ] Identify better hotspot placement.
- [ ] Store measurement history.

### Version 4 – Monitoring Dashboard

- [ ] Create a web-based monitoring interface.
- [ ] Display live connection status.
- [ ] Visualize RSSI measurements.
- [ ] Display latency history.
- [ ] Show network stability information.

### Version 5 – Intelligent Network Analysis

- [ ] Analyze network performance history.
- [ ] Identify recurring connectivity problems.
- [ ] Suggest better hotspot placement.
- [ ] Explore AI-based network diagnostics.

### Version 6 – Advanced Connectivity Distribution

- [ ] Explore compatible Wi-Fi router integration.
- [ ] Investigate internet sharing through a laptop or compatible router.
- [ ] Improve room-wide Wi-Fi coverage.
- [ ] Evaluate actual internet performance before and after changes.

## 📝 Development Blog

This repository will also serve as a technical development journal.

I plan to document each stage with photographs, wiring diagrams, code updates, test results, and lessons learned.

| Blog Entry | Topic |
|---|---|
| 01 | Identifying the Hostel Internet Connectivity Problem |
| 02 | Introducing the JioSmart Project |
| 03 | Selecting the ESP32-S3 |
| 04 | Connecting the I2C LCD |
| 05 | Programming with Arduino IDE |
| 06 | Establishing an iPhone Hotspot Connection |
| 07 | Understanding RSSI and Wi-Fi Signal Strength |
| 08 | Making JioSmart Portable with a Power Bank |
| 09 | Exploring Internet Connectivity Diagnostics |
| 10 | Future Dashboard and Intelligent Monitoring |

## 📚 Learning Outcomes

Working on JioSmart provides hands-on experience in:

**Embedded Systems**
- Microcontroller programming.
- GPIO configuration.
- I2C communication.
- Hardware integration.

**Networking**
- Wi-Fi Station mode.
- Wireless connectivity.
- RSSI interpretation.
- Network diagnostics.

**IoT Development**
- Hardware and software integration.
- Portable device design.
- Real-world prototyping.
- Future monitoring systems.

**Problem Solving**
- Debugging hardware connections.
- Troubleshooting firmware.
- Testing communication interfaces.
- Evaluating real-world network behaviour.

## 🌍 Potential Applications

The ideas explored in JioSmart can be extended to:

- Hostel and home Wi-Fi monitoring.
- Portable wireless diagnostics.
- Network signal mapping experiments.
- IoT connectivity monitoring.
- Educational embedded-systems projects.
- Small-scale network performance experiments.

## 🤝 Contributing

Suggestions, feedback, and technical contributions are welcome.

If you are interested in IoT, ESP32 development, embedded systems, or networking, feel free to explore the project.

You can contribute by:

1. Reporting bugs.
2. Suggesting new features.
3. Improving documentation.
4. Sharing hardware ideas.
5. Testing new firmware versions.

## 👨‍💻 Developer

**Sanjai Rathinam**

B.E. Computer Science and Engineering Student

Interests:
- Cybersecurity
- Internet of Things
- Networking
- Embedded Systems
- Hardware Projects

GitHub: [SANJAIRATHINAM-R](https://github.com/SANJAIRATHINAM-R)

Project Repository: [JioSmart-IoT](https://github.com/SANJAIRATHINAM-R/JioSmart-IoT)

## ⭐ Support the Project

If you find JioSmart interesting:

- Give this repository a ⭐ Star.
- Follow the development journey.
- Share suggestions and improvements.
- Explore the code and documentation.

---

<p align="center">
  <strong>JioSmart – Exploring Smarter Internet Monitoring Through IoT.</strong>
  <br>
  <em>Built with curiosity, experimentation, and continuous learning.</em>
</p>
