# Smart Traffic Light Using Density Detection

## Project Overview

Smart Traffic Light Using Density Detection is a hardware and software-based project developed to improve traffic signal management using IR sensors and an Arduino Uno.

In traditional traffic signal systems, signals usually operate with fixed time intervals regardless of the number of vehicles waiting on each road. This may result in unnecessary waiting time and inefficient traffic movement.

To address this problem, our project uses four IR sensors to detect vehicle presence on a four-road intersection. The Arduino Uno processes the sensor inputs and controls the traffic signal LEDs. An LCD display shows the active road pair and the corresponding timer.

## Objectives

- To detect vehicle presence using IR sensors.
- To develop a sensor-based traffic signal control system.
- To reduce unnecessary waiting time through traffic-responsive signal control.
- To display traffic signal timing using an LCD.
- To demonstrate an automated traffic management prototype.

## Key Features

- Four IR sensors for vehicle detection.
- Arduino Uno for processing sensor inputs.
- Automatic control of traffic signal LEDs.
- Traffic management for a four-road intersection.
- LCD display for showing the active road pair and timer.
- Hardware-based working prototype.

## Technologies Used

- **Programming Language:** Embedded C/C++
- **Microcontroller:** Arduino Uno
- **Development Environment:** Arduino IDE

## Components Required

### Hardware Components

1. Arduino Uno
2. Four IR Sensor Modules
3. LCD Display
4. Red, Yellow, and Green LEDs
5. Breadboard
6. Jumper Wires
7. USB Cable
8. Connecting Components

## Working Principle

1. The four IR sensors monitor vehicle presence on the respective roads.
2. The sensors send their input signals to the Arduino Uno.
3. The Arduino processes the received sensor information.
4. Based on the programmed control logic, the corresponding traffic signal LEDs are activated.
5. The LCD displays the active road pair and timer.
6. The process continues continuously to manage traffic at the intersection.

## System Architecture

The system consists of three main layers:

**1. Input Layer**

Four IR sensors detect vehicle presence on the four roads and send signals to the Arduino Uno.

**2. Processing Layer**

The Arduino Uno reads the sensor inputs and executes the traffic signal control program.

**3. Output Layer**

The traffic signal LEDs indicate the current signal status, while the LCD displays the active road pair and timer.

## Project Demonstration

The project is implemented as a working hardware prototype. The demonstration includes the sensor arrangement, Arduino-based control system, traffic signal LEDs, and LCD display.

**Demo Video:** Add your Google Drive video link here.

## Future Enhancements

- Camera-based vehicle detection.
- Emergency vehicle priority.
- IoT-based traffic monitoring.
- Pedestrian crossing management.
- Real-time traffic data analysis.

## Project Structure

```text
Smart-Traffic-Light/
│
├── README.md
├── DESCRIPTION.txt
├── Arduino_Code/
│   └── smart_traffic_light.ino
│
├── Project_Report/
│   └── Smart_Traffic_Light_Report.docx
│
├── Demonstration/
│   └── VIDEO_LINK.txt
│
└── Images/
    └── prototype.jpg
```

## Team Details

**Team Name:** TEAM AURA

**Department:** Computer Science and Engineering

**College:** R.M.K. Engineering College

## Team Members

1. Krishnan Susibalu
2. Keerthi Sree R
3. Keerthimanjusri S
4. Hyda Rachel T
5. Kowthami K

## Project Status

Working hardware and software prototype.

## Conclusion

The Smart Traffic Light Using Density Detection project demonstrates how IR sensors and an Arduino Uno can be used to develop a basic automated traffic signal management system. It provides a practical understanding of embedded systems, sensor integration, and automated control. The prototype can be further improved with advanced vehicle detection and real-time traffic monitoring technologies.

---

**Developed by TEAM AURA**  
**B.E. Computer Science and Engineering**  
**R.M.K. Engineering College**
