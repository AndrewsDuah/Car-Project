<div align="center">

# 🚗 Dual-Mode Bluetooth Arduino Car

**An Arduino Mega–based robot car that switches between smartphone-controlled driving and autonomous obstacle avoidance with a single button press.**

![Platform](https://img.shields.io/badge/platform-Arduino%20Mega%202560-00979D?logo=arduino&logoColor=white)
![Language](https://img.shields.io/badge/language-C%2B%2B%20(Arduino)-blue?logo=cplusplus&logoColor=white)
![Bluetooth](https://img.shields.io/badge/connectivity-Bluetooth%20LE%20(HM--10)-0082FC?logo=bluetooth&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-success)

[**▶ Watch the demo on YouTube**](https://youtu.be/UcN4Xsuvy_U?si=I_SyrluauRXdp308)

<img src="https://github.com/user-attachments/assets/143caa3a-6c31-4b76-824e-3241db2f5d9e" alt="Arduino car – front view" width="45%"/>
&nbsp;
<img src="https://github.com/user-attachments/assets/31f5589d-d865-4a30-bd5e-f7fc40fafd59" alt="Arduino car – side view" width="45%"/>

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Hardware](#-hardware)
- [Wiring & Pin Map](#-wiring--pin-map)
- [Software & Dependencies](#-software--dependencies)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [Repository Structure](#-repository-structure)
- [Configuration & Tuning](#-configuration--tuning)
- [Troubleshooting](#-troubleshooting)
- [Future Improvements](#-future-improvements)
- [Acknowledgements](#-acknowledgements)

---

## 📖 Overview

This project is a two-wheel-drive robot car built on an **Arduino Mega 2560**. It runs in two modes:

| Mode | Description |
|------|-------------|
| 🎮 **Manual** | Drive the car in real time from a smartphone using the **Dabble** app's gamepad over Bluetooth Low Energy (HM-10). |
| 🤖 **Autonomous** | The car drives forward on its own, detects obstacles with an **HC-SR04 ultrasonic sensor**, scans left and right with a **servo-mounted** sensor, and turns toward the clearer path. |

You switch modes from the phone (**Start** for autonomous, **Select** for manual), so you can hand control to the car and take it back at any time.

---

## ✨ Key Features

- **Two control modes in one sketch.** Manual and autonomous driving share one firmware, with button debouncing so a single press switches mode exactly once.
- **Wireless control from a smartphone.** Uses the Dabble app's GamePad module over an HM-10 BLE module.
- **Obstacle avoidance with a servo scan.** The ultrasonic sensor sits on a servo that turns 180° to compare the clearance on the left and on the right.
- **Filtered distance readings.** Each distance is the average of 10 ultrasonic pings, and a 30 ms echo timeout stops the loop from hanging when nothing echoes back.
- **PWM motor speed control.** Full speed (255) for straight driving and a lower speed (150) for controlled pivot turns.
- **Pivot steering.** The two wheels spin in opposite directions so the car turns on the spot.
- **Safe mode switching.** The motors stop every time the mode changes.

---

## 🧭 System Architecture

```
 ┌──────────────────┐   BLE    ┌──────────────┐  Serial3  ┌──────────────────────┐
 │  Smartphone      │ ───────▶ │  HM-10 BLE   │ ────────▶ │                      │
 │  (Dabble GamePad)│          │  Module      │           │   Arduino Mega 2560  │
 └──────────────────┘          └──────────────┘           │                      │
                                                           │  • Mode controller   │
 ┌──────────────────┐  Trig/Echo                          │  • Manual drive      │
 │ HC-SR04 Ultrasonic│ ◀──────────────────────────────────▶│  • Obstacle avoidance│
 └────────┬─────────┘                                     │                      │
          │ mounted on                                     └───┬──────────────┬───┘
 ┌────────▼─────────┐   PWM (pin 12)                           │ PWM + DIR    │
 │   Servo Motor    │ ◀────────────────────────────────────────┘              │
 └──────────────────┘                                     ┌───────────────────▼───┐
                                                           │   L298N Motor Driver  │
                                                           └─────┬───────────┬─────┘
                                                                 ▼           ▼
                                                          Left DC Motor  Right DC Motor
```

---

## 🛠 Hardware

| # | Component | Qty | Purpose |
|---|-----------|:---:|---------|
| 1 | Arduino Mega 2560 | 1 | Main microcontroller |
| 2 | L298N Dual H-Bridge Motor Driver | 1 | Drives and reverses the two DC motors |
| 3 | HC-SR04 Ultrasonic Sensor | 1 | Measures distance to obstacles |
| 4 | HM-10 Bluetooth LE Module | 1 | Wireless link to the smartphone |
| 5 | SG90 / MG90S Servo Motor | 1 | Turns the ultrasonic sensor left and right |
| 6 | DC Gear Motors + Wheels | 2 | Drive wheels |
| 7 | Car Chassis (with caster wheel) | 1 | Mechanical base |
| 8 | 9 V Battery (or equivalent pack) | 1 | Power supply |
| 9 | Breadboard | 1 | Power and signal distribution |
| 10 | Jumper Wires | — | Connections |

> 💡 **Tip:** DC motors draw a lot of current. If the Arduino resets or the motors are weak, power the L298N from a separate higher-capacity pack (for example 2× 18650 Li-ion cells) and connect all grounds together.

---

## 🔌 Wiring & Pin Map

### Motors (L298N)

| L298N Pin | Arduino Mega Pin | Function |
|-----------|:----------------:|----------|
| ENA | **D5** (PWM) | Right motor speed |
| IN1 | **D22** | Right motor direction 1 |
| IN2 | **D23** | Right motor direction 2 |
| ENB | **D6** (PWM) | Left motor speed |
| IN3 | **D24** | Left motor direction 1 |
| IN4 | **D25** | Left motor direction 2 |

### Sensors, Actuators & Communication

| Component | Pin | Arduino Mega Pin |
|-----------|-----|:----------------:|
| HC-SR04 | TRIG | **D28** |
| HC-SR04 | ECHO | **D29** |
| Servo | Signal | **D12** |
| HM-10 | TX → | **RX3 (D15)** |
| HM-10 | RX ← | **TX3 (D14)** |
| Buzzer *(optional)* | + | **D13** |

> ⚠️ The HM-10 uses 3.3 V logic on its RX pin. Use a voltage divider (for example 1 kΩ / 2 kΩ) between the Mega's TX3 and the HM-10's RX.
>
> On the Arduino Mega the Dabble library talks to Bluetooth over **Serial3** by default, at 9600 baud.

---

## 💻 Software & Dependencies

| Tool / Library | Purpose |
|----------------|---------|
| [Arduino IDE](https://www.arduino.cc/en/software) (1.8+ or 2.x) | Compiling and uploading the firmware |
| [`Dabble`](https://github.com/STEMpedia/Dabble) library by STEMpedia | Reads the smartphone gamepad over Bluetooth |
| `Servo` library (built into the Arduino IDE) | Servo control |
| [Dabble app](https://thestempedia.com/product/dabble/) (Android / iOS) | Smartphone gamepad interface |

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/AndrewsDuah/Car-Project.git
```

### 2. Install the Dabble library

In the Arduino IDE, open **Sketch → Include Library → Manage Libraries…**, search for **Dabble**, and install it.

### 3. Open the main sketch

The Arduino IDE expects each sketch to be in a folder with the same name. Create a folder called `sketch_oct14b_complete_car_project`, move `sketch_oct14b_complete_car_project.ino` into it, and open it in the IDE.

### 4. Upload

1. Select **Tools → Board → Arduino Mega or Mega 2560**.
2. Select the correct **Port**.
3. Click **Upload**.

> 📝 Disconnect the HM-10 while uploading if you have trouble flashing the board.

### 5. Connect the phone

1. Install and open the **Dabble** app.
2. Tap the **Bluetooth** icon and connect to the HM-10 module (it is often listed as `HMSoft` or `BT05`).
3. Open the **GamePad** module.

---

## 🎮 Usage

When the car powers on it is in **manual mode** and prints `Car Ready. Press Start to enter obstacle avoidance mode.` to the Serial Monitor (9600 baud).

| Gamepad Button | Action |
|----------------|--------|
| ⬆️ **Up** | Drive forward |
| ⬇️ **Down** | Drive backward |
| ⬅️ **Left** | Pivot left |
| ➡️ **Right** | Pivot right |
| ◻️ **Square** | Stop |
| ▶️ **Start** | Turn on **autonomous** obstacle-avoidance mode |
| ⏸ **Select** | Return to **manual** mode |

In manual mode the car only moves while you hold a direction button. It stops as soon as you let go.

---

## ⚙️ How It Works

### Mode Controller

Every time `loop()` runs, it reads the latest Dabble input and checks the **Start** and **Select** buttons. Each button has a debounce flag (`startPressedLast` / `selectPressedLast`), so holding a button switches the mode only once. The motors stop on every mode change.

### Autonomous Obstacle Avoidance

```
          ┌──────────────────────────┐
          │  Measure distance ahead  │◀─────────────────────┐
          └────────────┬─────────────┘                      │
                       ▼                                    │
             distance ≤ 45 cm ?  ── No ──▶ Drive forward ───┤
                       │ Yes                                │
                       ▼                                    │
          Stop → Reverse (300 ms) → Stop                    │
                       ▼                                    │
      Servo → 0° (right): measure │ Servo → 180° (left): measure
                       ▼                                    │
         right ≥ left ? ── Yes ──▶ Pivot right ──┐          │
                       │ No                      │          │
                       ▼                         ▼          │
                  Pivot left ──────────────▶ Stop ──────────┘
```

### Distance Measurement

`getDistance()` sends 10 ultrasonic pulses and averages the results:

```
distance (cm) = echo_duration (µs) × 0.034 / 2
```

If no echo comes back within **30 ms**, the reading is treated as the maximum range. Without this timeout, `pulseIn()` could block for up to a second.

### Motor Control

Each motor has two direction pins and one PWM speed pin on the L298N:

| Movement | Left Motor | Right Motor | Speed |
|----------|:----------:|:-----------:|:-----:|
| Forward | ⟳ Forward | ⟳ Forward | 255 |
| Backward | ⟲ Reverse | ⟲ Reverse | 255 |
| Pivot Left | ⟲ Reverse | ⟳ Forward | 150 |
| Pivot Right | ⟳ Forward | ⟲ Reverse | 150 |
| Stop | Off | Off | 0 |

---

## 📂 Repository Structure

The sketches are listed in the order they were developed, from testing single parts to the finished firmware.

| File | Stage | Description |
|------|:-----:|-------------|
| `sketch_sep30a_servotest.ino` | 1 | Servo test. Centers the servo at 90°. |
| `sketch_oct1b_Obstacle_avoidance_test.ino` | 2 | First obstacle-avoidance prototype (40 cm threshold). |
| `sketch_oct8c_Obstacle_Avoidance_complete.ino` | 3 | Refined autonomous mode with tuned speeds and turn timing. |
| `sketch_oct12a_car_test2.ino` | 4 | Autonomous mode with a 45 cm threshold and distance logging to the Serial Monitor. |
| `03_Gamepad_car_test.ino` | 5 | Manual Bluetooth gamepad control test with Dabble. |
| **`sketch_oct14b_complete_car_project.ino`** | ✅ **Final** | **Complete firmware with manual and autonomous modes, switched from the gamepad.** |

---

## 🔧 Configuration & Tuning

You can change these values at the top of `sketch_oct14b_complete_car_project.ino`:

| Variable | Default | Effect |
|----------|:-------:|--------|
| `motSpeed` | `255` | Speed for forward and reverse (0–255) |
| `turnMotSpeed` | `150` | Speed for pivot turns (0–255) |
| `thresholdDistance` | `45` | Distance in cm at which the car reacts to an obstacle |
| `numMeas` | `10` | Ultrasonic samples averaged per reading |
| `leftPos` / `rightPos` / `origPos` | `180` / `0` / `90` | Servo angles for looking left, right and straight ahead |
| `delay(400)` in `turnLeft()` / `turnRight()` | 400 ms | Turn duration, which sets how far the car rotates |

---

## 🩺 Troubleshooting

| Problem | Possible Cause / Fix |
|---------|----------------------|
| Car does not respond to the phone | Check that the HM-10 is on **Serial3** (pins 14/15) with TX and RX crossed, and that the app shows *Connected*. |
| One wheel spins the wrong way | Swap that motor's two wires on the L298N output, or swap its `Dir1` and `Dir2` pin numbers in the code. |
| Arduino resets when the motors start | The battery can't supply enough current. Use a separate supply for the motors and connect the grounds together. |
| Distance readings are always 0 or erratic | Check the TRIG/ECHO wiring and the 5 V supply to the sensor, and make sure nothing is blocking the sensor. |
| Car turns too much or too little | Change `turnMotSpeed` and the turn `delay()` values. |
| Servo jitters | Give the servo a stable 5 V supply and make sure its ground is shared with the Arduino. |

---

## 🔮 Future Improvements

- [ ] Use the gamepad's analog joystick (`getAngle()` / `getRadius()`) for proportional speed and steering
- [ ] Replace blocking `delay()` calls with non-blocking `millis()` timing so the car responds faster
- [ ] Use the buzzer on D13 to beep a warning when an obstacle is close
- [ ] Add line-following with IR sensors as a third mode
- [ ] Add wheel encoders for closed-loop speed control and accurate turns
- [ ] Show battery voltage in the app

---

## 🙏 Acknowledgements

- [STEMpedia](https://thestempedia.com/) for the Dabble app and library
- The [Arduino](https://www.arduino.cc/) open-source community

---

<div align="center">

**Built by [Andrews Duah](https://github.com/AndrewsDuah)**

If you found this project useful, consider giving it a ⭐!

</div>
