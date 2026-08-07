# 🚗 Driver Drowsiness Alert System using Arduino

> **A low-cost embedded safety system that detects driver drowsiness using an IR sensor and alerts the driver with an audible buzzer to help prevent road accidents caused by fatigue.**

![Platform](https://img.shields.io/badge/Platform-Arduino-blue.svg)
![Language](https://img.shields.io/badge/Language-C++-orange.svg)
![Microcontroller](https://img.shields.io/badge/Microcontroller-Arduino_Uno/Nano-green.svg)
![Sensor](https://img.shields.io/badge/Sensor-IR_Eye_Blink-red.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

---

# 📖 Overview

Driver fatigue is one of the leading causes of road accidents worldwide. Long hours of continuous driving reduce alertness and slow reaction time, increasing the likelihood of collisions.

The **Driver Drowsiness Alert System using Arduino** is designed as a simple yet effective safety solution that continuously monitors the driver's eye activity using an **IR eye-blink/proximity sensor**. If the system detects prolonged eye closure or inactivity beyond a predefined threshold, it assumes the driver is drowsy and immediately activates a **buzzer alarm** to wake the driver.

This project demonstrates the implementation of an affordable driver monitoring prototype using embedded systems.

---

# 🎯 Objectives

- Detect driver drowsiness in real time.
- Alert the driver immediately using an audible buzzer.
- Reduce accidents caused by fatigue.
- Develop a low-cost automotive safety prototype.
- Demonstrate embedded system applications in vehicle safety.

---

# ❗ Problem Statement

Driver fatigue contributes significantly to traffic accidents due to delayed reaction times and reduced concentration. Commercial driver monitoring systems are often expensive and inaccessible for many users.

The objective of this project is to develop a **budget-friendly Arduino-based driver drowsiness detection system** capable of monitoring eye activity and providing immediate alerts whenever signs of drowsiness are detected.

---

# ✨ Features

- 👁️ Real-time eye activity monitoring
- 🚨 Automatic drowsiness detection
- 🔊 Loud buzzer warning system
- ⚡ Low-cost hardware
- 🔋 Battery powered
- 🧩 Simple hardware implementation
- 📈 Expandable for advanced driver assistance systems
- 🚗 Suitable for educational automotive safety projects

---

# 🛠 Hardware Requirements

| Component | Quantity |
|------------|----------|
| Arduino Uno / Nano | 1 |
| IR Eye Blink / IR Proximity Sensor | 1 |
| Active Buzzer | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |
| Battery / 5V Power Supply | 1 |

---

# 💻 Software Requirements

- Arduino IDE
- Arduino AVR Board Package
- USB Driver for Arduino
- Embedded C/C++

---

# ⚙️ Working Principle

The entire system continuously monitors the driver's eye movement using an IR sensor.

### Step 1

The IR sensor emits infrared light towards the driver's eye.

↓

### Step 2

The reflected infrared signal changes depending on whether the eye is open or closed.

↓

### Step 3

Arduino continuously reads the sensor output.

↓

### Step 4

If eye activity is detected:

- Timer resets
- Driver is assumed to be awake
- Buzzer remains OFF

↓

### Step 5

If no activity is detected for more than **3 seconds**:

- Driver is assumed to be drowsy
- Arduino activates the buzzer

↓

### Step 6

Once eye movement resumes:

- Timer resets
- Alarm stops
- Monitoring continues

---

# 🧠 System Architecture

```
            Driver Eye
                 │
                 ▼
        IR Eye Blink Sensor
                 │
                 ▼
          Arduino Uno/Nano
                 │
       --------------------
       │                  │
       ▼                  ▼
 Time Monitoring      Decision Logic
       │                  │
       └──────────┬───────┘
                  ▼
             Buzzer Alarm
                  │
                  ▼
          Driver Alerted
```

---

# 🔌 Circuit Diagram

## IR Sensor

| IR Sensor | Arduino |
|-----------|----------|
| VCC | 5V |
| GND | GND |
| OUT | D2 |

---

## Buzzer

| Buzzer | Arduino |
|----------|----------|
| Positive | D3 |
| Negative | GND |

---

# 📌 Pin Connections

| Arduino Pin | Connected Device |
|--------------|----------------|
| D2 | IR Sensor Output |
| D3 | Buzzer |
| 5V | Sensor VCC |
| GND | Common Ground |

---

# 📂 Project Structure

```
Driver-Drowsiness-Alert-System-using-Arduino/
│
├── Arduino_Code/
│   └── Driver_Drowsiness.ino
│
├── Circuit_Diagram/
│   └── Circuit.png
│
├── Block_Diagram/
│   └── BlockDiagram.png
│
├── Images/
│   ├── Prototype.jpg
│   └── Working.jpg
│
├── Documentation/
│   └── Project_Report.pdf
│
├── LICENSE
└── README.md
```

---

# 💡 Arduino Code

```cpp
#define irSensor 2
#define buzzer 3

unsigned long lastActiveTime = 0;

const int thresholdTime = 3000;

void setup()
{
    pinMode(irSensor, INPUT);
    pinMode(buzzer, OUTPUT);
}

void loop()
{
    int sensorState = digitalRead(irSensor);

    if(sensorState == HIGH)
    {
        lastActiveTime = millis();
        digitalWrite(buzzer, LOW);
    }
    else
    {
        if(millis() - lastActiveTime > thresholdTime)
        {
            digitalWrite(buzzer, HIGH);
        }
    }
}
```

---

# ▶️ How to Run

1. Install Arduino IDE.
2. Connect Arduino to your PC.
3. Wire the IR sensor and buzzer.
4. Open the Arduino sketch.
5. Select the correct board.
6. Select the COM port.
7. Upload the code.
8. Power the Arduino.
9. Position the IR sensor near the driver's eye.
10. Test by keeping the eye closed for more than 3 seconds.

---

# 📊 Flowchart

```
Start

   │

Initialize Arduino

   │

Read IR Sensor

   │

Eye Activity?

 ┌───────────────┐
 │               │
Yes             No
 │               │
Reset Timer      Check Time
 │               │
 │        Time > Threshold?
 │               │
 │         ┌─────────────┐
 │         │             │
 │        Yes            No
 │         │             │
 │   Turn ON Buzzer   Continue
 │
Turn OFF Buzzer

 │

Repeat
```

---

# 🚀 Applications

- Driver safety systems
- Smart vehicles
- Automotive embedded systems
- Fatigue monitoring
- Transportation industry
- Educational embedded projects
- Driver assistance systems
- Automobile research

---

# 🌟 Advantages

- Low cost
- Easy to build
- Fast response
- Low power consumption
- Portable
- Expandable
- Beginner friendly
- Reliable prototype

---

# ⚠️ Limitations

- Basic IR sensing only
- Sensitive to sensor placement
- Cannot detect head posture
- No face recognition
- No camera-based eye tracking
- Prototype accuracy depends on calibration

---

# 🔮 Future Improvements

- 📷 ESP32-CAM based eye tracking
- 🤖 OpenCV computer vision
- 🧠 AI-based fatigue detection
- 📱 Mobile application
- 🌐 IoT cloud monitoring
- 📍 GPS accident notification
- 📲 GSM emergency messaging
- 📳 Steering wheel vibration alert
- 🎤 Voice warning system
- 🚘 Vehicle ignition control
- ☁️ Data logging and analytics

---

# 📈 Expected Output

- IR sensor continuously monitors eye activity.
- Driver remains active → No alarm.
- Driver becomes inactive for more than 3 seconds → Buzzer activates.
- Alarm stops automatically when eye movement resumes.

---

# 📚 Learning Outcomes

Through this project, you will learn:

- Arduino programming
- Digital sensor interfacing
- Embedded system design
- Automotive safety concepts
- Real-time monitoring
- Timer-based event detection
- Buzzer interfacing
- Driver assistance system fundamentals

---

# 📸 Project Demonstration

Suggested repository images:

- Circuit Diagram
- Breadboard Setup
- Arduino Prototype
- IR Sensor Placement
- Driver Monitoring Setup
- Testing Images
- Block Diagram
- Flowchart

---

# 🤝 Contributing

Contributions are welcome!

You can improve this project by:

- Adding AI-based eye tracking
- Improving detection accuracy
- Integrating ESP32-CAM
- Developing a mobile dashboard
- Adding cloud connectivity
- Optimizing power consumption

Fork the repository, create a new branch, commit your changes, and submit a pull request.

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute this project for educational and research purposes.

---

# 👨‍💻 Author

**Koushik M**

**BE Mechatronics Engineering**

The Oxford College of Engineering, Bangalore

Embedded Systems • Robotics • IoT • Automation • Edge AI

---

# ⭐ Support

If you found this project helpful:

- ⭐ Star this repository
- 🍴 Fork it
- 🛠 Contribute improvements
- 📢 Share it with fellow developers

---

## 🚗 Making Roads Safer with Embedded Intelligence.
