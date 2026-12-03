# SentinelX – Smart Security & Intrusion Detection System

## 1. Introduction
SentinelX is a smart security and intrusion detection system developed using the ESP8266 NodeMCU microcontroller. It uses a PIR sensor to detect human movement and an ultrasonic sensor to detect nearby objects. When an intrusion is detected, it raises an alert using an LED and a buzzer, and shows the system status on a simple Wi-Fi page.

## 2. Objective
The main objective of this project is to build a simple and low-cost security system that detects movement and nearby objects, gives an instant alert, and lets the user check the system status over Wi-Fi.

## 3. Components Used
- ESP8266 NodeMCU
- PIR Motion Sensor (HC-SR501)
- Ultrasonic Sensor (HC-SR04)
- Green LED with 220 ohm Resistor
- Active Buzzer
- 1k ohm and 2k ohm Resistors (voltage divider for the ECHO pin)
- Jumper Wires
- Breadboard
- USB Cable
- Computer/Laptop
- Wi-Fi Connection

## 4. Working Principle
1. The NodeMCU powers on, connects to Wi-Fi and starts the status page.
2. The PIR sensor checks for movement in front of it.
3. The ultrasonic sensor measures the distance to the nearest object.
4. If movement is detected, or an object comes closer than the set distance, an intrusion is declared.
5. The LED and buzzer turn on, and the status page shows INTRUSION.
6. When the area is clear again, the LED and buzzer turn off and the page shows SAFE.

## 5. Technologies Used
- Embedded Systems
- Internet of Things (IoT)
- ESP8266
- Arduino IDE
- Sensor Interfacing (PIR and Ultrasonic)
- Wi-Fi Communication

## 6. Features
- Detects movement and nearby objects
- Instant alert with LED and buzzer
- Wi-Fi status page (SAFE / INTRUSION)
- Safe 3.3V logic using a voltage divider on the ultrasonic ECHO pin
- Simple, low-cost, breadboard-only build
- Easy to adjust the detection distance in code

## 7. Applications
- Rooms and laboratories
- Offices and cabins
- Homes and shops
- Storage rooms and cupboards
- Educational institutions

## 8. Conclusion
SentinelX provides a simple and efficient security solution. By combining a PIR sensor, an ultrasonic sensor and the ESP8266, the system detects intrusions quickly, alerts the user instantly, and reports its status over Wi-Fi.
