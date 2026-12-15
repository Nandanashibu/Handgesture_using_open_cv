# ✋ Gesture-Controlled Robotic Hand

A webcam watches your hand, OpenCV finds each finger, and a 3D-printed robotic hand copies the movement in real time.
It started as a mini project on **Arduino UNO**, was later upgraded to **ESP32**, and is now installed as a
**trainer kit at the Department of ECE, Sree Narayana Gurukulam College of Engineering (SNGCE)**.
Developed at DARC (Drone Application and Robotics Centre), TKM College of Engineering.

<!-- Add a photo or GIF of the hand here, e.g. ![Robotic hand](images/robotic_hand.jpg) -->

## How it works

```
Webcam ──► OpenCV + MediaPipe (cvzone) ──► finger states ──► USB serial ──► Arduino UNO / ESP32 ──► 5 × MG996R servos ──► robotic fingers
```

1. `cvzone`'s `HandDetector` (MediaPipe) finds 21 landmarks on the hand.
2. The Python script works out a state for each finger (thumb, index, middle, ring, pinky).
3. It sends one packet per frame over serial, e.g. `$21022`: a `$` start marker, then one digit per finger.
4. The Arduino sketch reads the packet and turns each servo to **0° (down), 90° (half) or 180° (up)**.

## Two tracking modes

| Script | Finger states | How it decides |
|---|---|---|
| `hand_tracking_2_positions.py` | open / closed | cvzone `fingersUp()` |
| `hand_tracking_3_positions.py` | down / half / up | distance from finger base to tip (thresholds 40 px and 80 px; tune for your camera distance) |

## Hardware

| Part | Notes |
|---|---|
| Arduino UNO or ESP32 | runs `Arduino_file/Arduino_file.ino` |
| 5 × MG996R servo | thumb → pin 7, index → 9, middle → 11, ring → 8, pinky → 10 |
| External 5–6 V supply | servos draw too much current for USB power; share ground with the board |
| USB webcam | any; 640 × 480 is enough |
| 3D-printed hand | tendons pulled by the servos |

## Run it

1. Upload `Arduino_file/Arduino_file.ino` to the board (Arduino IDE, `Servo` library).
2. Install the Python packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Start tracking, giving your board's serial port:
   ```bash
   python hand_tracking_3_positions.py --port COM8          # Windows
   python hand_tracking_3_positions.py --port /dev/ttyUSB0  # Linux
   ```
   Press `q` to quit. `--camera 1` picks a different webcam.

## Tech

Python · OpenCV · MediaPipe / cvzone · pyserial · Arduino (C++) · ESP32 · servo control

## Team

Nandana Shibu, Parthiv Roshan, Lekshmi Devika P R, Nihal Ebrahim. Guide: Dr. Nishanth N, ECE, TKMCE.
