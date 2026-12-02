# Mini Air Defence System

A small cyber-physical security prototype that combines **computer vision**, **Arduino-controlled hardware** and **IoT alerts**. An ultrasonic radar sweeps the area, a YOLOv11 model checks the camera feed for target objects, and when both agree the turret fires and a photo alert is sent to Telegram.

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![YOLOv11](https://img.shields.io/badge/YOLO-v11-00FFFF)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?logo=arduino&logoColor=white)
![Processing](https://img.shields.io/badge/Processing-radar%20UI-006699)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

<p align="center">
  <img src="docs/images/hardware-setup.jpeg" alt="Hardware prototype: ultrasonic sensor on a servo, trigger servo and Arduino on a foam base" width="600">
</p>

> **Demo video:** [docs/demo.mp4](docs/demo.mp4)

## How it works

```mermaid
flowchart LR
    U[Ultrasonic sensor<br/>on radar servo] -->|distance| A[Arduino UNO]
    A -->|scan angle + distance| P[Processing<br/>radar display]
    A -->|TARGET_FOUND| PY[Python + YOLOv11]
    C[Webcam] --> PY
    PY -->|F = fire| A
    A --> S[Aim + trigger servos,<br/>LED, buzzer]
    PY -->|alert + photo| T[Telegram bot]
```

1. **Radar sweep** – the Arduino sweeps a servo-mounted ultrasonic sensor from 0° to 180° and streams `scan a=<angle> d=<distance>` over serial.
2. **Proximity trigger** – anything closer than 20 cm points the aim servo at that angle and sends `TARGET_FOUND`.
3. **Vision check** – the Python app runs YOLOv11 on the webcam feed. Target classes are drawn in green, everything else in red, and the HUD shows `SAFE` / `NOT SAFE`.
4. **Engage** – if the sensor fires *and* YOLO sees a target, Python sends `F`; the Arduino runs the trigger servo, LED and buzzer.
5. **Alert** – the frame is saved and sent to Telegram with a text alert.

A manual mode is also available: press `F` in the Python window or in the Processing radar window.

## Features

- Real-time object detection with YOLOv11 (runs on CPU)
- Sensor + vision confirmation before firing, to reduce false triggers
- Servo-based radar sweep and aiming
- Radar-style visualisation in Processing
- Telegram text and photo alerts
- Manual fire from the camera HUD or the radar display

## Repository structure

```
.
├── arduino/air_defence/air_defence.ino   # Radar sweep, detection and fire control
├── processing/radar/radar.pde            # Radar visualisation and manual fire
├── python/main.py                        # YOLOv11 vision, serial control, Telegram alerts
├── docs/
│   ├── images/                           # Photos and screenshots
│   ├── demo.mp4                          # Demo video
│   └── mid-project-review.pptx           # Project review presentation
├── requirements.txt
└── LICENSE
```

## Hardware

| Component | Arduino pin |
| --- | --- |
| Ultrasonic sensor – TRIG | 9 |
| Ultrasonic sensor – ECHO | 10 |
| Radar sweep servo | 6 |
| Aim servo | 5 |
| Trigger servo | 3 |
| LED | 12 |
| Buzzer | 2 |

Also needed: Arduino UNO, a USB webcam (or laptop camera) and a computer to run the Python app.

## Getting started

### 1. Arduino

Open `arduino/air_defence/air_defence.ino` in the Arduino IDE, select **Arduino UNO** and the correct port, then upload. The sketch uses the built-in `Servo` library and talks at **115200 baud**.

### 2. Python vision system

```bash
git clone https://github.com/dhirenv-21/MINI-AIR-DEFENCE-SYSTEM.git
cd MINI-AIR-DEFENCE-SYSTEM
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Configure with environment variables (PowerShell example):

```powershell
$env:ARDUINO_PORT = "COM11"              # your Arduino's serial port
$env:CAMERA_INDEX = "1"                  # 0 = laptop camera, 1 = external webcam
$env:TELEGRAM_BOT_TOKEN = "<bot token>"  # optional
$env:TELEGRAM_CHAT_ID = "<chat id>"      # optional
```

Then run:

```bash
python python/main.py
```

The `yolo11n.pt` weights download automatically on first run. Captured frames are saved to `captures/`. If the Telegram variables are not set, alerts are skipped.

**Controls:** `F` – manual fire · `Q` – quit

### 3. Radar display (optional)

Open `processing/radar/radar.pde` in [Processing](https://processing.org/), set `portName` to your Arduino port and run it. Press `F` to fire at the current sweep angle.

> **Note:** on most systems only one program can open a serial port at a time, so the radar display and the Python app cannot share the same Arduino connection simultaneously.

### Target classes

Detection targets are set in `TARGET_CLASSES` in `python/main.py` using COCO class IDs:

| ID | Class |
| --- | --- |
| 24 | backpack |
| 39 | bottle |
| 41 | cup |
| 67 | cell phone |
| 73 | book |

## Screenshots

<p align="center">
  <img src="docs/images/telegram-alerts.png" alt="Telegram alerts showing a detected bottle and target captured messages" width="420">
</p>

## Applications

- Smart surveillance
- Restricted-area security
- Cyber-physical systems (CPS) research and teaching

## Team

- Annareddy Pardhav Reddy
- Dhiren Vasudeva
- R Gagan Chowdary
- C Sai Hardhik Reddy
- Chunduru Venkata Abhiram

## License

Released under the [MIT License](LICENSE).
