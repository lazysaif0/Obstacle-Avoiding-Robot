# 🚗 Arduino Obstacle Avoiding Car

An autonomous robotic car built using an Arduino Uno, ultrasonic sensor, servo motor, DC motors, and an Adafruit Motor Driver Shield.

The project demonstrates the fundamentals of embedded systems, robotics, sensor integration, and autonomous navigation. The car detects obstacles in its path, evaluates available space, and automatically changes direction to avoid collisions.

## 📸 Project Overview

<!-- Add a photograph of your completed car here -->

![Obstacle Avoiding Car](images/car_top.jpeg)

## ✨ Features

- Autonomous obstacle detection.
- Distance measurement using an HC-SR04 ultrasonic sensor.
- Servo-controlled ultrasonic sensor positioning.
- Automatic forward and backward movement.
- Left and right turning based on distance measurements.
- Four-motor control through a motor driver shield.
- Gradual motor speed acceleration.

## 🛠️ Hardware Components

| Component | Purpose |
|---|---|
| Arduino Uno | Main microcontroller |
| Adafruit Motor Shield | Controls four DC motors |
| 4 × DC Gear Motors | Vehicle movement |
| HC-SR04 Ultrasonic Sensor | Obstacle detection |
| Servo Motor | Rotates ultrasonic sensor |
| Robot Chassis | Physical vehicle structure |
| Wheels | Vehicle movement |
| Jumper Wires | Electrical connections |
| Battery | Power supply |
| Switch | Power control |

## ⚙️ How It Works

The car uses an ultrasonic sensor to measure the distance between itself and nearby objects.

The Arduino processes the distance readings and controls the motors through the motor driver shield.

### Obstacle Avoidance Algorithm

1. The car moves forward while the detected distance is greater than 15 cm.
2. When an obstacle is detected within 15 cm, the car stops.
3. The car moves backward briefly.
4. The servo rotates the ultrasonic sensor towards the right (50°) and measures the distance.
5. The sensor then checks the left direction (170°).
6. The Arduino compares both distance readings.
7. The car turns towards the direction with more available space.
8. The process repeats continuously.

The ultrasonic sensor returns to its center position (115°) after each directional scan.

## 🔌 Circuit Diagram

The following diagram illustrates the hardware connections between the Arduino-compatible motor shield, motors, ultrasonic sensor, servo motor, battery, and switch.

![Circuit Diagram](images/Circuit%20Diagram.jpg))

### Arduino Pin Connections

| Component | Arduino Connection |
|---|---|
| Ultrasonic Trigger (TRIG) | A0 |
| Ultrasonic Echo (ECHO) | A1 |
| Servo Signal | D10 |
| Motor 1 | M1 |
| Motor 2 | M2 |
| Motor 3 | M3 |
| Motor 4 | M4 |

**Note:** The DC motors connect to the motor shield rather than directly to Arduino pins.

## 💻 Software and Libraries

### Development Environment
- Arduino IDE
- Arduino Uno
- C/C++ (Arduino programming)

### Libraries Used

| Library | Purpose | Source |
|---|---|---|
| AFMotor | DC motor control | [Adafruit Library](https://learn.adafruit.com/adafruit-motor-shield/library-install) |
| NewPing | Ultrasonic distance measurement | [GitHub](https://github.com/livetronic/Arduino-NewPing) |
| Servo | Servo motor control | [GitHub](https://github.com/arduino-libraries/Servo) |

## 🚀 Installation and Setup

1. Clone this repository:

   ```bash
   git clone [YOUR_REPOSITORY_URL](https://github.com/lazysaif0/Obstacle-Avoiding-Robot.git)
   ```

2. Open the project `.ino` file using Arduino IDE.

3. Install the required libraries:
   - AFMotor
   - NewPing
   - Servo

4. Connect the Arduino Uno to your computer.

5. Select the correct board and COM port in Arduino IDE.

6. Upload the program to the Arduino Uno.

7. Power the robot and test its obstacle detection capabilities.

## 📂 Repository Structure

```text
Arduino-Obstacle-Avoiding-Car/
│
├── README.md
│
├── src/
│   └── ARDUINO_OBSTACLE_AVOIDING_CAR.ino
│
├── images/
│   ├── car-front.jpg
│   ├── car-side.jpg
│   ├── car-top.jpg
│   └── circuit-diagram.webp
│
└── LICENSE
```

## 🔮 Future Improvements

- Add Bluetooth remote-control functionality.
- Implement adjustable motor speed.
- Improve obstacle detection and navigation.
- Improve power management and battery efficiency.
- Add more advanced autonomous navigation capabilities.

## 📚 Learning Outcomes

Through this project, I gained practical experience with:

- Arduino programming and microcontroller control.
- Embedded systems and hardware integration.
- Ultrasonic distance measurement.
- DC motor and servo motor control.
- Motor driver interfacing.
- Basic autonomous robotics and decision-making algorithms.

## 👨‍💻 Author

Saif Sajid

**Project Category:** Robotics | Embedded Systems | Arduino

**Platform:** Arduino Uno

**Programming Language:** C/C++
