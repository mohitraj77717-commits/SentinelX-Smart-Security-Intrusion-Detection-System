# SentinelX – Smart Security & Intrusion Detection System

A simple IoT-based intrusion detection system built with a **NodeMCU ESP8266**, a **PIR motion sensor** and an **HC-SR04 ultrasonic sensor**. When movement is detected, or an object comes closer than a set distance, the system turns on an **LED** and a **buzzer**. The ESP8266's Wi-Fi hosts a simple status page that shows whether the area is **SAFE** or in **INTRUSION**.

Project submitted at **K.R. Mangalam University** (B.Tech CSE – AI & ML), ECE Capstone.

## Features
- Detects human movement (PIR) and nearby objects (ultrasonic)
- Instant local alert with LED and buzzer
- Basic Wi-Fi status page (SAFE / INTRUSION)
- Low-cost, breadboard-only build, no soldering
- Easy to adjust: the distance threshold is a single value in the code

## Components
| Component | Purpose |
|---|---|
| NodeMCU ESP8266 | Main controller with built-in Wi-Fi |
| PIR motion sensor | Detects movement |
| HC-SR04 ultrasonic sensor | Measures distance to a nearby object |
| Green LED + 220 ohm resistor | Visual alert |
| Active buzzer | Audible alert |
| 1k and 2k ohm resistors | Voltage divider for the ECHO pin (5V to about 3.3V) |
| Breadboard and jumper wires | Connections |

## Circuit Connections
| Component pin | NodeMCU pin |
|---|---|
| PIR VCC | VIN (5V) |
| PIR GND | GND |
| PIR OUT | D5 |
| Ultrasonic VCC | VIN (5V) |
| Ultrasonic GND | GND |
| Ultrasonic TRIG | D6 |
| Ultrasonic ECHO | Voltage divider, then D7 |
| LED anode (+) | D1 through 220 ohm resistor |
| LED cathode (-) | GND |
| Buzzer + | D0 |
| Buzzer - | GND |

> **Note:** ESP8266 pins work at 3.3V only. The HC-SR04 ECHO pin outputs 5V, so it must go through a voltage divider (1k ohm in series, 2k ohm to GND) before reaching D7. Pins D3, D4 and D8 are avoided because they affect booting.

## How It Works
1. NodeMCU powers on, connects to Wi-Fi and starts the status page. The PIR sensor needs about 30 to 60 seconds to warm up.
2. The PIR output is read in a loop (HIGH means motion).
3. The ultrasonic sensor measures the distance in cm.
4. If motion is detected, or the distance is below the threshold, an intrusion is declared.
5. The LED and buzzer turn on and the status page shows **INTRUSION**.
6. When both conditions clear, the LED and buzzer turn off and the page shows **SAFE**.

## Software and Tools
- Arduino IDE with the ESP8266 board package
- ESP8266WiFi and ESP8266WebServer libraries
- Serial Monitor for debugging

## Limitations
- Status page works on the same 2.4 GHz Wi-Fi network only
- PIR can give false triggers from heat sources or sunlight
- Ultrasonic sensor has a narrow beam and limited range
- No event logging; live status only

## Future Scope
- Log intrusion events with date and time
- Phone notifications
- Camera for visual verification
- Keypad or card to arm and disarm

## Team SentinelX
| Name | Roll No. |
|---|---|
| Mohit Raj | 2601730369 |
| Sourav | 2601730345 |
| Kabir | 2601730351 |
| Sumit | krmu2653730 |
| Garvit Yadav | KRMU2654152 |
| Pushan Sharma | krmu2650964 |

**Faculty:** Dr. Niraj Kumar Pathak | **Section:** G

## Documentation
See the full project report: [`SentinelX_Project_Report.pdf`](./SentinelX_Project_Report.pdf)
