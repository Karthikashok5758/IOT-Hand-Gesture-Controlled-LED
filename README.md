# Hand Gesture Controlled LED

Control an LED's brightness in real time using hand gestures — no physical dial, no buttons. A webcam tracks your hand, measures the distance between your thumb and index finger, and streams that value to an Arduino as a PWM signal to dim or brighten the LED accordingly.

Built during an **IoT Developer Internship at Hackwit Technologies** (Jan–Feb 2024).

## How it works

```
Webcam frame → MediaPipe hand landmark detection → thumb-index distance
→ pyFirmata2 (serial) → Arduino PWM pin → LED brightness
```

1. **OpenCV** captures live video from the webcam.
2. **MediaPipe Hands** detects 21 hand landmarks per frame; this project uses landmark 4 (thumb tip) and landmark 8 (index fingertip).
3. The Euclidean distance between those two points is computed each frame — pinch your fingers together and the distance shrinks, spread them apart and it grows.
4. **pyFirmata2** streams that distance value over serial to an Arduino running the standard Firmata protocol, writing it directly to a PWM-capable pin.
5. The Arduino's onboard PWM hardware converts that value into a variable voltage, dimming or brightening the connected LED.

## Features

- Real-time hand gesture detection via webcam
- LED brightness mapped continuously to thumb-index finger distance
- Simple, dependency-light stack — no custom Arduino firmware needed (uses stock Firmata)
- Easily adaptable to control other PWM-driven outputs (motors, buzzers, etc.)

## Hardware

- Arduino board (any model with a PWM-capable pin)
- LED + 220Ω resistor
- USB cable
- Webcam

## Software

- Python 3.6+
- Libraries: `opencv-python`, `mediapipe`, `pyfirmata2`

Install dependencies:

```bash
pip install -r requirements.txt
```

## Setup

1. **Arduino side:**
   - Wire an LED (with a 220Ω resistor) to Arduino pin 3.
   - Flash the **StandardFirmata** sketch onto the Arduino: in the Arduino IDE, go to `File → Examples → Firmata → StandardFirmata`, then Upload. This lets the Arduino receive PWM commands over serial without needing any custom firmware.

2. **Python side:**
   - Update the `COM3` port in `hand_gesture_led_control.py` to match your Arduino's actual port (check Device Manager on Windows, or `ls /dev/tty.*` on Mac/Linux).
   - Run the script.

## Usage

```bash
python hand_gesture_led_control.py
```

A webcam window opens. Show your hand to the camera and pinch your thumb and index finger together or apart — the LED brightness updates in real time. Press `q` to quit.

## Code Overview

Key parts of `hand_gesture_led_control.py`:

- `mp_hands.Hands(max_num_hands=2)` — initializes the MediaPipe hand tracker.
- `handLandmarks.landmark[4]` / `landmark[8]` — thumb tip and index fingertip landmark coordinates.
- `math.sqrt((thumbTip.x - indexTip.x)**2 + (thumbTip.y - indexTip.y)**2)` — computes normalized distance between the two points.
- `ledPin.write(distance)` — sends that distance directly as a PWM duty-cycle value to the Arduino.
- `if distance < 0.09: ledPin.write(0)` — turns the LED fully off below a small pinch threshold, to avoid flicker/noise at very close distances.

## Troubleshooting

- **Webcam not detected:** ensure it's connected and not in use by another app; try restarting the script.
- **Arduino not recognized:** double-check the COM port and confirm the StandardFirmata sketch uploaded successfully.
- **LED brightness behaving oddly:** adjust the `0.09` threshold distance in the code to match your own hand size/camera distance.

## Author

**Karthik A** — B.Tech Information Technology
Built during Internship, Hackwit Technologies
