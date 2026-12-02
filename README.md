# IMP-AgriBot

**Autonomous agricultural robot for crop health monitoring.**

A Raspberry Pi 5 rover that drives itself to waypoints, photographs plants,
and classifies crop health **on-device** with a TFLite model — no cloud, no
accelerator. A farmer-facing Mission Control dashboard shows live telemetry,
the camera feed, and scan results, and doubles as a teleop drive station.

Built as a graduation project (completed December 2026).

---

## What it does

- **Autonomous waypoint missions** — proportional-control navigation with
  encoder + IMU fusion (EKF). Mean arrival error **9.8 ± 1.9 cm** over
  1.4–1.7 m missions (5-run test).
- **On-device AI plant scanning** — MobileNetV3-Small (16-class PlantVillage
  subset, **95.1% validation accuracy**) runs as a 3.7 MB TFLite float16 model
  at **3.5 ms/frame (282 FPS)** on the Pi 5 CPU. Scans trigger automatically
  at each waypoint via a ROS 2 topic handshake, or on demand from the
  dashboard.
- **Safety-hardened driving** — dual HC-SR04 ultrasonic sensors with a
  motor-level emergency cut-off (30 cm, debounced) that works for *all*
  command sources; autonomous missions pause on obstacle and resume when
  clear.
- **Mission Control dashboard** — Flask + rosbridge web UI: live sensor
  cards, GPS health map, embedded camera, WASD/keyboard teleop, waypoint
  Save/Run/Stop, one-click "Scan Plant", and a results table.
- **Power-on autonomy** — systemd services bring the full stack up in ~90 s;
  reachable at `yvette-pi5.local` via mDNS.

---

## Demo Videos

End-to-end demos, each with dual POV (dashboard + real-life):

| Test | Dashboard POV | Real-life POV |
|------|---------------|---------------|
| Ultrasonic obstacle stop (improved, 1 Dec) | [Watch](https://youtu.be/4btWdkOrOe8) | [Watch](https://youtu.be/GNJMFewPJcA) |
| Ultrasonic obstacle stop (cardboard box) | [Watch](https://youtu.be/XHkHF5v-2wc) | [Watch](https://youtu.be/-JXfTU7jOtc) |
| Manual control + plant scan | [Watch](https://youtu.be/tSp8ncJ1XFc) | [Watch](https://youtu.be/VKS7jtWA2Ts) |
| Autonomous waypoint mission + plant scan | [Watch](https://youtu.be/Mr4ZZyHnhVE) | [Watch](https://youtu.be/NUCjJyEKzwE) |

More footage — [leaf class scanning](https://youtu.be/SkqaUM2IZ9Q) ·
[manual control](https://youtu.be/nw-MIkIiZFI) ·
[manual control using dashboard](https://youtu.be/Y43O8ZLnX90) ·
[dashboard showcase + waypoint demo](https://youtu.be/ORlWATcgQac)

---

## Robot Photos

| | |
|---|---|
| ![Front view — dual ultrasonic sensors (HC-SR04) in 3D-printed mounts, webcam on riser](https://github.com/user-attachments/assets/cf223609-d9b5-4f9b-943d-5c1b165eca53) | ![Side view — breadboard wiring, Pi 5 on standoffs, dual ultrasonic pods](https://github.com/user-attachments/assets/aa858476-b671-4ba7-ac85-174ed969046e) |
| *Front: dual HC-SR04 ultrasonic sensors (yellow/green mounts), USB webcam on elevated riser* | *Side: full wiring loom, Pi 5 GPIO headers, sensor pods at bumper height* |
| ![Underside — 4WD TT motors, yellow wheels, LM393 encoder discs](https://github.com/user-attachments/assets/af192b4a-c6f2-4a61-832b-2365e25afbe6) | ![Top view — Raspberry Pi 5, L298N driver, buck converter, I2C modules](https://github.com/user-attachments/assets/9e8cccec-46a0-4d88-b288-747bbdf0d812) |
| *Underside: 4× TT motors with 20-slot encoder discs + LM393 speed sensors* | *Top: Pi 5 (Ethernet/USB visible), L298N, power distribution, BNO055 IMU* |

---

## Hardware

| Component | Purpose |
| --- | --- |
| Raspberry Pi 5 (Ubuntu 24.04, ROS 2 Jazzy) | Main computer |
| USB Webcam (1080p, V4L2) | Plant imaging |
| MobileNetV3-Small (TFLite float16) | On-device disease classification (16 classes) |
| BNO055 IMU (I2C, onboard fusion) | Orientation + gyro + accel for EKF |
| NEO-8M GNSS (UART) | GPS waypoints + position fix |
| 4× LM393 wheel encoders (GPIO) | Odometry + distance tracking |
| AHT30 (I2C) | Temperature + humidity |
| 4× TT motors + dual L298N drivers | 4-wheel differential drive |
| 2× HC-SR04 ultrasonic sensors | Front emergency stop |
| 3S LiPo 11.1V 5500mAh | Power (~3.5 h runtime) |

> The BNO055 was a shop substitution for the ordered MPU9250 — kept
> deliberately: its onboard fusion processor outputs a ready quaternion,
> so no Madgwick/Mahony library is needed.

---

## Software Architecture

ROS 2 package `robot_control` — 10 processes started by a single launch file:

| Node | Role |
| --- | --- |
| `camera_stream` | Flask MJPEG stream + shares every frame via `/tmp/latest_frame.jpg` |
| `motor_driver` | PWM differential drive, motor-level emergency cut-off, watchdog |
| `encoder_node` | 4-wheel counting, signed odometry + TF |
| `imu_node` | BNO055 fusion, `/imu/data` at 20 Hz |
| `gps_node` | NEO-8M parser, `/fix` at 1 Hz |
| `env_node` | AHT30 temperature/humidity |
| `ekf_node` | `robot_localization` — fuses odometry + IMU → `/odometry/filtered` |
| `waypoint_follower` | Autonomous nav with pause-resume + scan handshake |
| `ultrasonic_node` | Dual HC-SR04, rolling-median filtered, debounced stop |
| `ai_inference` | Event-driven TFLite scanner (`/waypoint/reached` or `/ai/scan_trigger`) |

**AI-waypoint integration** — the follower publishes `/waypoint/reached` →
AI classifies the shared frame → publishes `/waypoint/scan_done` → follower
resumes to the next waypoint. Frame sharing through `/tmp/latest_frame.jpg`
avoids camera device contention between the stream and the scanner.

**Dashboard** (Flask, port 8080) — all sensor data over roslib.js/rosbridge
WebSocket, camera proxy with zero hardcoded IPs, throttled heavy topics,
atomic JSON results logging.

---

## Key Specs

| Metric | Value |
| --- | --- |
| AI model | MobileNetV3-Small, 16 classes (PlantVillage subset) |
| Validation accuracy | **95.1%** |
| Inference speed | 3.5 ms/frame (282 FPS) on Pi 5 CPU |
| Navigation accuracy | 9.8 ± 1.9 cm mean arrival error (5 runs) |
| Platform | Raspberry Pi 5, Ubuntu 24.04, ROS 2 Jazzy |
| EKF output | 5 Hz, encoders + IMU (`two_d_mode`) |
| Waypoint navigation | Proportional control, 15 cm tolerance |
| Emergency stop | Motor-level cut-off, 30 cm, debounced, pause-resume |
| Runtime | ai-edge-litert + NumPy 1.26.4 |
| BOM cost | SGD 396 |

---

## Repository Structure

```text
robot_control/
├── robot_control/              # ROS 2 nodes
│   ├── camera_stream.py        # MJPEG stream + frame sharing
│   ├── ai_inference.py         # TFLite scanner (auto + manual trigger)
│   ├── motor_driver.py         # PWM drive + emergency cut-off
│   ├── encoder_node.py
│   ├── imu_node.py
│   ├── gps_node.py
│   ├── env_node.py
│   ├── waypoint_follower.py    # Autonomous nav + scan handshake
│   └── ultrasonic_node.py      # Filtered dual-sensor stop
├── launch/
│   └── bringup.launch.py       # 10-process bringup
├── config/
│   └── ekf.yaml
├── dashboard/                  # Mission Control (Flask)
├── models/                     # plant_health.tflite + class_names.json
├── training/                   # PlantVillage training pipeline
└── docs/                       # Build log, status, command reference
```

---

## Quick Start

```bash
# 1. SSH into the Pi
ssh yvette_pi@yvette-pi5.local

# 2. Start the robot stack
cd ~/ros2_ws
source install/setup.bash
ros2 launch robot_control bringup.launch.py

# 3. Open in browser
# Mission Control:  http://yvette-pi5.local:8080
```

---

## Documentation

| File | Contents |
| --- | --- |
| **[Build Log](docs/BUILD_LOG.md)** | Dated development history |
| **[Project Status](docs/STATUS.md)** | Final system state, GPIO pinout |
| **[Command Reference](docs/COMMAND_REFERENCE.md)** | All commands, fixes, file locations |

---

## Future Work

- Multi-waypoint field missions with geotagged plant photos
- Outdoor GPS waypoint accuracy validation
- ADS1115 battery monitoring
- Enclosure for weather-resistant field deployment

---

*Yvette Lee EnQi (25034155) — Graduation Project, 2026*
