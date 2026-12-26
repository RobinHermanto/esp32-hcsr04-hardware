# Auto-Scaling IoT Backend — ESP32 & HC-SR04 Hardware Documentation

Hardware documentation for a collaborative Cloud Computing project (**Group 5**) titled *Auto-Scaling IoT Backend Using Kubernetes Horizontal Pod Autoscaler (HPA)*. The overall system receives real-time distance readings from an ESP32 and three HC-SR04 ultrasonic sensors via HTTP POST (JSON to `/api/sensor` roughly every 1 second), processed by a containerized Flask backend (Docker) running on a local Minikube Kubernetes cluster (Ubuntu Server VM) with automatic replica scaling.

## My Role & Contribution
- **Role:** Member 1 — Hardware Lead (Wiring & Sensors)
- Assembled the ESP32 development board on an expansion board and mounted three HC-SR04 ultrasonic sensors (left, center, right) on a mini breadboard.
- Organized jumper wiring and implemented exact GPIO pin mapping across all three sensors.
- Performed electrical safety checks regarding 5V vs. 3.3V logic levels and ESP32 strapping pin behavior prior to software/firmware integration.

## Hardware Components
| Component | Quantity | Purpose |
| :--- | :---: | :--- |
| ESP32 Development Board | 1 | Reads ultrasonic sensors and transmits data via Wi-Fi |
| ESP32 Expansion Board | 1 | Mounting base and stable 5V/3.3V power header distribution |
| HC-SR04 Ultrasonic Sensor | 3 | Distance measurement (left, center, right positions) |
| Mini Breadboard | 1 | Solderless mounting layout for the three sensors |
| Jumper Wires | As needed | Power and signal routing between sensors and ESP32 GPIOs |
| USB Cable & Laptop/PC | 1 set | Power supply and flashing interface for the ESP32 |

## GPIO Pin Mapping (Wiring)
| Sensor Position | Trig Pin | Echo Pin |
| :--- | :---: | :---: |
| Left (*Kiri*) | GPIO 16 | GPIO 17 |
| Center (*Tengah*) | GPIO 22 | GPIO 23 |
| Right (*Kanan*) | GPIO 2 | GPIO 4 |

## Assembly Documentation
### 1. Three HC-SR04 Sensors Mounted on Breadboard
![Three HC-SR04 sensors arranged on a mini breadboard](breadboard-sensors.png)

### 2. Full ESP32 & Expansion Board Wiring
![ESP32 on expansion board wired to three HC-SR04 sensors](esp32-wiring.png)

## Technical Observations & Recommendations
1. **Voltage Level Mismatch (5V vs. 3.3V):** The HC-SR04 sensors are powered at 5V, meaning the `Echo` pin outputs a 5V signal, while ESP32 GPIO pins operate at 3.3V. Although the prototype functions, adding a **voltage divider** on each `Echo` line is recommended for long-term microcontroller safety.
2. **Strapping Pin Usage (`GPIO 2`):** The right sensor's `Trig` line currently uses `GPIO 2`, which is an ESP32 strapping pin that can affect the boot process. Moving it to a neutral GPIO pin is recommended to prevent potential boot failures in future iterations.
