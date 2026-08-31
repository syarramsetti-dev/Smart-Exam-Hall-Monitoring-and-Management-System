# Smart Exam Hall Monitoring and Management System

An intelligent **Embedded C-based examination hall management system** developed using the **LPC2148 ARM7 microcontroller**. The system automates examination timing, provides real-time environmental monitoring, displays the remaining examination time, and gives visual and audible alerts to improve examination hall management and reduce manual timing errors.

---

## 📌 Project Overview

The **Smart Exam Hall Monitoring and Management System** is designed to make examination management more accurate, reliable, and user-friendly.

The system integrates an **RTC (Real-Time Clock), 16×2 LCD, 4×4 Matrix Keypad, LM35 temperature sensor, multiplexed 7-segment displays, LEDs, buzzer, and external interrupts** with the LPC2148 microcontroller.

Before an examination, the invigilator can securely configure the RTC, examination start time, and examination duration using a password-protected configuration mode. Once the examination starts, the system automatically manages the countdown and provides different alerts according to the remaining examination time.

The system also continuously monitors the examination hall temperature and records the examination start and end times using the RTC.

---

## 🎯 Objectives

The main objectives of this project are:

* Display the current RTC date and time on the LCD.
* Monitor and display the examination hall temperature.
* Configure examination duration using a 4×4 matrix keypad.
* Implement an automatic examination countdown timer.
* Display the remaining examination time using two multiplexed 7-segment displays.
* Provide Green, Yellow, and Red LED indications based on the remaining examination time.
* Provide password-protected access for configuration.
* Allow RTC date/time and examination settings to be modified securely.
* Implement Pause/Resume functionality using an external interrupt.
* Automatically record examination start and end times.
* Reduce manual timing errors and improve examination hall monitoring efficiency.

---

## 🧩 System Architecture

The LPC2148 ARM7 microcontroller acts as the central controller of the system.

### Inputs

* **RTC** – Provides current date and time.
* **4×4 Matrix Keypad** – Used for password entry and examination configuration.
* **Switch-1 / External Interrupt 0** – Used to enter the secured configuration mode.
* **Switch-2 / External Interrupt 1** – Used for Pause/Resume functionality.
* **LM35 Temperature Sensor** – Measures the examination hall temperature.

### Outputs

* **16×2 LCD** – Displays RTC time, temperature, and examination information.
* **Two Multiplexed 7-Segment Displays** – Display the remaining examination time.
* **Green LED** – Indicates more than 10 minutes remaining.
* **Yellow LED** – Indicates the final 10 minutes.
* **Red LED** – Indicates the final 1 minute.
* **Buzzer** – Indicates the completion of the examination.

---

## 📊 Block Diagram

The overall system consists of the following major modules:

```text
                         ┌───────────────────────┐
                         │      LPC2148          │
                         │     ARM7 MCU          │
                         └───────────┬───────────┘
                                     │
        ┌────────────────────────────┼────────────────────────────┐
        │                            │                            │
        ▼                            ▼                            ▼
     INPUTS                     PROCESSING                    OUTPUTS
        │                            │                            │
 ┌─────────────┐              ┌─────────────┐              ┌─────────────┐
 │     RTC     │─────────────►│             │─────────────►│    LCD      │
 └─────────────┘              │             │              └─────────────┘
                              │             │
 ┌─────────────┐              │  LPC2148    │─────────────► 7-Segment
 │   Keypad    │─────────────►│   ARM7      │
 └─────────────┘              │             │─────────────► LEDs
                              │             │
 ┌─────────────┐              │             │─────────────► Buzzer
 │  Switches   │─────────────►│             │
 └─────────────┘              │             │
                              │             │
 ┌─────────────┐              │             │
 │    LM35     │─────────────►│             │
 └─────────────┘              └─────────────┘
```

---

## ⚙️ Hardware Requirements

| Component                           | Purpose                                            |
| ----------------------------------- | -------------------------------------------------- |
| **LPC2148**                         | Main ARM7 microcontroller                          |
| **16×2 LCD**                        | Displays time, temperature, and examination status |
| **4×4 Matrix Keypad**               | Password entry and configuration                   |
| **Switches**                        | External interrupt inputs                          |
| **7-Segment Displays**              | Displays remaining examination time                |
| **LM35**                            | Measures room temperature                          |
| **LEDs**                            | Provides examination status indication             |
| **Buzzer**                          | Provides examination completion alert              |
| **USB-UART Converter / DB-9 Cable** | Communication/programming interface                |

These are the hardware components specified for the project.

---

## 💻 Software Requirements

* **Embedded C Programming**
* **Flash Magic**

The application is intended to follow structured, modular, industry-standard embedded programming practices with proper naming conventions and test-case validation.

---

# 🔄 System Working

## 1. Normal Monitoring Mode

When the system is powered on, it operates in normal monitoring mode.

The LCD continuously displays:

* Current date
* Current time
* Room temperature

The RTC provides the current date and time, while the LM35 sensor continuously measures the room temperature.

---

## 2. Secure Configuration Mode

The invigilator can enter configuration mode using **Switch-1**, which is connected to **External Interrupt 0**.

Before allowing any configuration changes, the system requests an administrator password through the 4×4 keypad.

### If the password is correct:

The invigilator can:

* Edit the RTC date.
* Edit the RTC time.
* Set the examination start time.
* Configure the examination duration.

### If the password is incorrect:

Access to the configuration mode is denied, and the system returns to normal monitoring mode.

---

# ⏱️ Examination Countdown

Once the examination starts, the system records the exact examination start time using the RTC.

The countdown timer is then initiated automatically.

During the examination:

**LCD displays:**

* Current RTC time
* Room temperature
* Remaining examination time

**7-Segment displays:**

* Remaining examination time in minutes
* Range: **00–99 minutes**

This allows both students and invigilators to easily monitor the progress of the examination.

---

# 🚦 Examination Status Indicators

The project uses a three-level LED warning system.

| Remaining Time           | LED Status | Meaning                               |
| ------------------------ | ---------- | ------------------------------------- |
| **More than 10 minutes** | 🟢 Green   | Sufficient examination time remaining |
| **Final 10 minutes**     | 🟡 Yellow  | Examination is approaching completion |
| **Final 1 minute**       | 🔴 Red     | Examination is about to end           |
| **00 minutes**           | 🔔 Buzzer  | Examination completed                 |

When the countdown reaches zero, the buzzer is activated to indicate the end of the examination.

---

# 🌡️ Temperature Monitoring

An **LM35 temperature sensor** is used to continuously monitor the examination hall temperature.

The measured temperature is displayed on the LCD along with the examination information.

This allows the invigilator to identify unfavourable environmental conditions that could affect the examination environment.

---

# ⏸️ Pause / Resume Functionality

**Switch-2** is connected to **External Interrupt 1** and provides Pause/Resume functionality.

### Press Switch-2 once

The examination countdown is paused.

### Press Switch-2 again

The countdown resumes from exactly where it was stopped.

This feature can be useful during:

* Unexpected disturbances
* Technical problems
* Official announcements
* Other situations requiring temporary suspension of the examination timer

The pause/resume mechanism helps maintain accurate and fair examination timing.

---

# 📝 Automatic Examination Logging

The RTC is also used to automatically record:

* Examination start time
* Examination end time

These records can be displayed on the LCD and can be used for administrative verification and documentation.

---

# 🔁 Complete System Workflow

```text
                 POWER ON
                    │
                    ▼
          Initialize LPC2148
                    │
                    ▼
        Read RTC + LM35 Sensor
                    │
                    ▼
       Display Time & Temperature
                    │
                    ▼
       ┌────────────────────────┐
       │ Switch-1 Pressed?      │
       └───────────┬────────────┘
                   │
             Yes   │
                   ▼
          Password Authentication
                   │
          ┌────────┴────────┐
          │                 │
       Correct           Incorrect
          │                 │
          ▼                 ▼
   Configuration       Return to
       Mode            Monitoring
          │
          ▼
   Set RTC / Start Time /
   Examination Duration
          │
          ▼
    Examination Starts
          │
          ▼
   Record Start Time
          │
          ▼
    Start Countdown
          │
          ▼
 Display Time + Temperature
 + Remaining Time
          │
          ▼
   Update 7-Segment
       Display
          │
          ▼
   Check Remaining Time
          │
    ┌─────┼───────────┐
    ▼     ▼           ▼
  >10min  ≤10min    ≤1min
    │     │           │
  Green  Yellow      Red
    │     │           │
    └─────┼───────────┘
          │
          ▼
    Countdown = 0?
          │
         Yes
          ▼
   Record End Time
          │
          ▼
       Buzzer ON
          │
          ▼
    Examination End
```

---

# 🔌 Interrupt Handling

The project uses external interrupts to handle important user interactions without continuously polling the switches.

### External Interrupt 0

Used for:

* Entering configuration mode
* Password authentication
* RTC configuration
* Examination start-time configuration
* Examination duration configuration

### External Interrupt 1

Used for:

* Pausing the examination timer
* Resuming the examination timer

This interrupt-driven approach allows the system to respond to important events efficiently.

---

# 🛠️ Technologies & Concepts Used

### Microcontroller

* LPC2148
* ARM7 architecture

### Programming

* Embedded C

### Embedded Concepts

* GPIO interfacing
* LCD interfacing
* Matrix keypad interfacing
* 7-segment display interfacing
* ADC-based sensor interfacing
* RTC interfacing
* External interrupts
* Timer/countdown logic
* Multiplexing
* Embedded system state/control logic

### Sensors & Peripherals

* RTC
* LM35 temperature sensor
* LCD
* Keypad
* LEDs
* Buzzer
* 7-segment displays

---

# 📁 Project Modules

The application can be organized into modular drivers such as:

```text
Smart-Exam-Hall-Monitoring-System/
│
├── README.md
│
├── src/
│   ├── main.c
│   ├── lcd.c
│   ├── lcd.h
│   ├── keypad.c
│   ├── keypad.h
│   ├── rtc.c
│   ├── rtc.h
│   ├── adc.c
│   ├── adc.h
│   ├── timer.c
│   ├── timer.h
│   ├── interrupt.c
│   ├── interrupt.h
│   ├── seven_segment.c
│   └── seven_segment.h
│
├── inc/
│   └── header files
│
├── docs/
│   ├── block_diagram.png
│   └── project_documentation.pdf
│
└── tests/
    └── test_cases.md
```

> **Note:** The above folder structure is a recommended GitHub organization. The project document specifies the required functionality and components but does not specify a particular source-code folder structure.

---

# 🧪 Testing Considerations

The project is intended to follow proper embedded software development practices and include complete test-case validation.

Important test scenarios include:

| Test Case              | Expected Result                       |
| ---------------------- | ------------------------------------- |
| Power ON               | System initializes correctly          |
| RTC operation          | Current date/time displayed           |
| Temperature sensor     | Temperature displayed on LCD          |
| Correct password       | Configuration mode is allowed         |
| Incorrect password     | Configuration access denied           |
| Examination start      | Countdown begins                      |
| More than 10 minutes   | Green LED active                      |
| Final 10 minutes       | Yellow LED active                     |
| Final 1 minute         | Red LED active                        |
| Countdown reaches 00   | Buzzer activates                      |
| Pause switch           | Countdown pauses                      |
| Resume switch          | Countdown continues from paused value |
| Examination completion | End time recorded                     |

The project requirements emphasize proper structure, naming conventions, modular design, and complete test-case validation.

---

# 🌟 Key Features

* ✅ LPC2148 ARM7-based embedded system
* ✅ RTC-based accurate examination timing
* ✅ Password-protected configuration
* ✅ Examination duration configuration
* ✅ Automatic countdown timer
* ✅ Dual 7-segment remaining-time display
* ✅ Real-time temperature monitoring
* ✅ Three-level LED examination alerts
* ✅ Examination completion buzzer
* ✅ External Interrupt 0 configuration control
* ✅ External Interrupt 1 Pause/Resume control
* ✅ Automatic examination start/end time recording
* ✅ Modular embedded-system design

---

# 🎓 Learning Outcomes

This project provides practical experience in:

* Embedded C programming
* ARM7/LPC2148 microcontroller programming
* Peripheral interfacing
* RTC-based time management
* LCD and keypad interfacing
* ADC and temperature sensor interfacing
* 7-segment multiplexing
* External interrupt handling
* Timer and countdown implementation
* Embedded system debugging and testing
* Modular and structured embedded software development

---

# 🚀 Applications

The concept can be adapted for:

* Educational institutions
* Examination halls
* Training centers
* Certification/testing centers
* Automated classroom timing systems
* Other environments requiring controlled timing and status indication

---

# 🔮 Future Improvements

Possible future enhancements could include:

* Centralized monitoring of multiple examination halls
* Data storage for examination records
* PC/mobile-based monitoring
* Network connectivity
* Automatic report generation
* Additional environmental sensors
* Real-time remote notifications

> These are potential extensions and are **not part of the current implementation described in the project document**.

---

# 📷 Project Demonstration

The following images show the **actual implemented hardware and system outputs** of the Smart Exam Hall Monitoring and Management System.

## 🧩 System Block Diagram

The block diagram shows the LPC2148 ARM7 microcontroller as the central controller and its interaction with the RTC, 4×4 keypad, LM35 temperature sensor, ADC, external interrupt, LCD, multiplexed 7-segment display, LED warning system, and buzzer.

![System Block Diagram](images/system_architecture.png)

## 🔐 Password-Protected Configuration

The LCD displays the secure configuration menu, providing options to edit the RTC time, examination time, password, and exit the configuration mode.

![Password Protected Configuration](images/configuration_menu.jpg)

## 🔑 Password Entry

The 4×4 matrix keypad is used to enter the administrator password before accessing protected configuration settings.

![Password Entry](images/password_entry.jpg)

## 🖥️ Live Monitoring and Remaining Time

During normal operation, the LCD displays the current RTC time, date, room temperature, and pause information. The multiplexed 7-segment display shows the remaining examination time.

![Live Monitoring](images/live_monitoring.jpg)

## 🧰 Project Hardware Setup

The hardware implementation includes the LPC2148 development board, LCD, keypad, 7-segment display, LEDs, switches, and supporting connections.

![Project Hardware Setup](images/live_monitoring.jpg)

---

# 📚 Project Documentation

The project documentation contains the complete aim, objectives, hardware/software requirements, system architecture, workflow, and operating sequence.

---

## 👨‍💻 Author

**Sukumar Yarramsetti**

B.Tech – Electronics and Communication Engineering

Embedded Systems

---

## ⭐ Project Summary

The **Smart Exam Hall Monitoring and Management System** demonstrates how an ARM7-based embedded system can combine **real-time clock management, countdown timing, temperature monitoring, user authentication, interrupt handling, visual indicators, and automatic event logging** into a single practical application.

By reducing dependence on manual timing and monitoring, the system provides a reliable and cost-effective approach to examination hall management.

---

