# IMP-AgriBot

**Autonomous agricultural robot for crop health monitoring.**
A Raspberry Pi 5–powered rover that navigates to GPS waypoints, captures plant
images, and classifies crop health on-device using a TFLite model — with
real-time sensor data, teleop drive control, indoor autonomous waypoint
navigation with emergency stop hardening, **AI scan at each waypoint**
(event-driven scanner + scan handshake), and results displayed on a unified
farmer-facing Mission Control dashboard.

**MAJOR MILESTONE (29 Oct 2026):** End-to-end autonomous navigation + AI scan
integration VERIFIED — robot drives, arrives, scans, and resumes autonomously.

**UPDATE (2 Nov 2026):** Manual AI Scan Mode added — on-demand classification
from dashboard without waypoint setup.

**UPDATE (10 Nov 2026):** Three root causes fixed — motor PWM floor reduced
(0.4→0.25), EKF IMU absolute yaw disabled (encoders own yaw), ultrasonic
sensors moved to 5V power (was 3.3V).

**UPDATE (12 Nov 2026):** AI model retrained at 95.1% val (RTX 5050/WSL2).

**UPDATE (14 Nov 2026):** AI pipeline FIXED end-to-end — double-preprocessing
bug squashed. Feed `[0, 255]` float; model's internal `preprocess_input` handles
normalization. Direct tests: 4/4 correct at 99–100%.

**UPDATE (18 Nov 2026):** Navigation verified end-to-end — single-run mission:
turn-to-align (139° initial error) → drive 3.19 m → arrival 0.12 m → scan
handshake → watchdog timeout stop. "Turns wrong / vibrates" regression
diagnosed: underdamped heading control (fix: angular gain 0.8→0.5).
Ultrasonic chain verified smooth tracking with no phantom readings.

**UPDATE (20 Nov 2026):** systemd autostart implemented — `agribot.service`
(ROS 2 stack) + `dashboard.service` (Flask :8080). Power-on to full
operation in ~90 s. mDNS hostname `yvette-pi5.local` configured. Critical
lgpio notify pipe bug fixed under systemd (`WorkingDirectory` fix).

**UPDATE (24 Nov 2026):** Final report submitted — all chapters complete
including Ch.5 PM & Quality Management Review. All Mr Wong feedback
addressed (BOM SGD 396, literature fixes, abstract ≤200 words, CAD figure,
power diagram, scan-handshake flowchart). Known limitations documented.

**UPDATE (25 Nov 2026):** Motor brush root cause found — worn front motor
brushes identified via nudge test (steering scrub wear). Fix:
`min_pwm 0.25 → 0.30` compensates higher startup current. Driving normally
verified. Camera multi-viewer lag diagnosed — per-client `generate_frames()`
race on `camera.read()`; source healthy at 21 fps. Fix designed (single
capture thread). Emergency-stop hold re-verified live.

**UPDATE (27 Nov 2026):** Ultrasonic timer overrun fixed — rolling-median
redesign + 0.02 s echo timeout cut CPU from ~82% to ~31%. Threshold updated
to 30 cm (2 consecutive close to trigger, ~10 clear to release). Camera
reduced to 640×480 @ 15 fps. Dashboard shutdown button added.

**UPDATE (28–29 Nov 2026):** Demo video evidence recorded — three end-to-end
demos, dual POV (dashboard + real-life): ultrasonic obstacle stop, manual
control + plant scan, 1-waypoint autonomous mission + plant scan.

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
| Raspberry Pi 5 (Ubuntu 24.04, ROS2 Jazzy) | Main computer |
| USB Webcam (1080p, V4L2) | Plant imaging |
| MobileNetV3-Small (TFLite float16) | On-device disease classification (16 classes) |
| BNO055 IMU (I2C, onboard fusion) | Orientation + gyro + accel for EKF |
| NEO-8M GNSS (UART) | GPS waypoints + position fix |
| 4× LM393 wheel encoders (GPIO) | Odometry + distance tracking |
| AHT30 (I2C) | Temperature + humidity |
| 4× TT motors + dual L298N drivers | 4-wheel differential drive |
| 2× HC-SR04 ultrasonic sensors | Front emergency stop (<10 cm) |
| 3S LiPo 11.1V 5500mAh | Power (~3.5 h runtime) |

> **Note:** The Pi Camera Module v2 was retired — Ubuntu 24.04 lacks the
> `rpicam` ISP stack. USB webcam (V4L2/UVC) is plug-and-play.
> >
> The shop substituted BNO055 for the originally ordered MPU9250. Kept
> deliberately: onboard fusion processor outputs ready quaternion (no
> Madgwick/Mahony library needed).

---

## Software Architecture

- **ROS2 package `robot_control`** — 10 live processes:
- `camera_stream` — Flask MJPEG stream (port 5000) + writes every frame to `/tmp/latest_frame.jpg`
- `motor_driver` — PWM differential drive + emergency cut-off + watchdog latch fix, subscribes `/cmd_vel`
- `encoder_node` — 4-wheel counting + signed odometry + TF
- `imu_node` — BNO055 I2C fusion, publishes `/imu/data` at 20 Hz
- `gps_node` — NEO-8M UART parser, publishes `/fix` at 1 Hz
- `env_node` — AHT30 temp/humidity, publishes `/env/*`
- `ekf_node` — `robot_localization`, fuses `/odom` + `/imu/data` → `/odometry/filtered` (5 Hz)
- `waypoint_follower` — indoor autonomous nav, pause-resume on emergency + scan handshake
- `ultrasonic_node` — 2× HC-SR04 front sensors, debounced emergency stop
- `ai_inference` — **event-driven TFLite scanner**: triggers on `/waypoint/reached` (autonomous) or `/ai/scan_trigger` (manual), classifies shared frame with MobileNetV3 normalization (img/127.5-1.0), publishes `/plant_health` + `/waypoint/scan_done`
- **AI pipeline** — PlantVillage → 16-class subset (15 diseases + Other) →
  MobileNetV3-Small transfer learning → TFLite float16 (**95.1% val accuracy**,
  retrained 12 Nov 2026 on RTX 5050/WSL2 with FULL dataset). **Fixed 14 Nov:**
  feed `[0, 255]` float — model's baked-in `preprocess_input` handles
  normalization. Double-preprocessing bug (pipeline `[-1,1]` + model internal)
  squashed.
- **Mission Control dashboard** (Flask, port 8080) — unified page with live
sensor cards (GPS, odom, heading, environment, AI scan), embedded camera +
drive pad, **keyboard WASD/arrow control**, **waypoint Save/Run/Stop buttons**,
**"Scan Plant" button** (manual AI scan with status indicator), **Clear Log
button**, GPS health map, results table. All sensor data via `roslib.js` over
rosbridge WebSocket. Camera proxy with zero hardcoded IPs. Throttle rates on
heavy topics to prevent rosbridge queue overflow.
- **Web drive control** — browser teleop at `/control` (standalone) and
embedded in Mission Control. WASD + speed slider + auto-stop.
- **Emergency stop v2** — motor-level cut-off in `motor_driver.py` (zeroes
motors for ALL cmd_vel sources). Waypoint follower pause-resume: freezes
on obstacle, auto-resumes when clear. Ultrasonic noise filtering:
staggered pings, median-of-3, 5-reading debounce, 2cm glitch filter.
- **AI-waypoint integration** — event-driven scan handshake: follower publishes
`/waypoint/reached` → AI classifies → publishes `/waypoint/scan_done` →
follower auto-resumes to next waypoint. Frame sharing via `/tmp/latest_frame.jpg`
avoids camera device contention.
- **Manual AI Scan Mode** — on-demand classification without waypoint setup.
Dashboard "Scan Plant" button publishes `/ai/scan_trigger` → AI grabs shared
frame → classifies → updates AI Last Scan card + Results Table. Logged as
"WP-00" in `results.json`.
- **One-command bringup** — `ros2 launch robot_control bringup.launch.py`
starts the full robot stack (10 processes: 9 ROS nodes + camera stream).

---

## Results

**Navigation accuracy (5 runs)** — arrival error 7–12 cm, mean 9.8 ± 1.9 cm
over 1.4–1.7 m missions; clean-start missions ~3.5 s (24 Nov 2026)

**Demo video evidence** — three end-to-end demos, dual POV (28–29 Nov 2026):

| Test | Dashboard POV | Real-life POV |
|------|---------------|---------------|
| Ultrasonic obstacle stop (cardboard box) | [Watch](https://youtu.be/XHkHF5v-2wc) | [Watch](https://youtu.be/-JXfTU7jOtc) |
| Manual control + plant scan | [Watch](https://youtu.be/tSp8ncJ1XFc) | [Watch](https://youtu.be/VKS7jtWA2Ts) |
| 1-waypoint autonomous mission + plant scan | [Watch](https://youtu.be/Mr4ZZyHnhVE) | [Watch](https://youtu.be/NUCjJyEKzwE) |

**Navigation verified end-to-end** — single-run mission: turn-to-align
(139° initial error) → drive 3.19 m → arrival 0.12 m → scan handshake
("Other: 73.9%" non-plant rejection) → watchdog timeout stop. No
interventions. (18 Nov 2026)

**Working autonomous navigation + AI scan** — end-to-end mission verified:
Run → Drive → Arrive → Scan → Resume → Complete. ~5 cm accuracy over 1 m.
(29 Oct 2026)

**AI-waypoint integration** — event-driven scanner with scan handshake
(28 Oct 2026)

**Emergency stop v2** — motor-level cut-off with pause-resume waypoint
navigation (22 Oct 2026)

**Mission Control dashboard** — live sensor strip, camera, drive pad, GPS map,
and results table (9 Oct 2026)

**Live end-to-end inference test** — robot camera classifying a leaf displayed
on phone (30 Sep 2026)

**TFLite performance** on Pi 5 CPU — no accelerator needed:
3.5 ms/frame, 282 FPS

---

## Documentation

| File | Contents |
| --- | --- |
| **[Build Log](docs/BUILD_LOG.md)** | Dated progress history with photos |
| **[Project Status](docs/STATUS.md)** | Current progress, GPIO pinout, critical path |
| **[Command Reference](docs/COMMAND_REFERENCE.md)** | All commands, quick fixes, file locations |

---

## Repository Structure

```javascript
robot_control/
├── robot_control/              # ROS2 nodes
│   ├── camera_stream.py         # + frame sharing to /tmp/latest_frame.jpg
│   ├── capture.py
│   ├── ai_inference.py          # + event-driven waypoint scanner + manual scan
│   ├── motor_driver.py          # + emergency cut-off + watchdog latch
│   ├── encoder_node.py
│   ├── imu_node.py
│   ├── gps_node.py
│   ├── env_node.py
│   ├── waypoint_follower.py     # + scan handshake
│   └── ultrasonic_node.py       # + noise filtering
├── launch/
│   └── bringup.launch.py        # 10-process bringup
├── config/
│   └── ekf.yaml                 # robot_localization EKF config (5 Hz)
├── dashboard/                    # Mission Control (Flask)
│   ├── app.py                    # Server + camera proxy + /api/clear
│   ├── result_logger.py
│   ├── data/results.json
│   ├── templates/index.html      # Mission Control page + scan buttons
│   └── drive/control.html        # Standalone drive page
├── models/                       # plant_health.tflite + class_names.json
├── training/                     # PlantVillage training pipeline scripts
└── docs/                         # Build log, status, command reference, figures
```

---

## Quick Start

```bash
# 1. SSH into the Pi
ssh yvette_pi@[PI_IP]

# 2. Start the robot stack (10 processes: 9 ROS nodes + camera stream)
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 launch robot_control bringup.launch.py

# 3. In a second terminal, start the dashboard
python3 ~/ros2_ws/src/robot_control/dashboard/app.py

# 4. Open in browser
# Mission Control:  http://[PI_IP]:8080
# Camera only:      http://[PI_IP]:5000
# Drive page:       http://[PI_IP]:5000/control
```

---

## Key Specs

| Metric | Value |
| --- | --- |
| AI model | MobileNetV3-Small, 16 classes (retrained 12 Nov 2026, RTX 5050/WSL2) |
| Validation accuracy | **95.1%** |
| Inference speed | 3.5 ms/frame (282 FPS) |
| Platform | Raspberry Pi 5, Ubuntu 24.04 |
| ROS2 distro | Jazzy Jalisco |
| Runtime | ai-edge-litert + NumPy 1.26.4 |
| IMU publish rate | 20 Hz (NDOF mode, onboard fusion) |
| GPS publish rate | 1 Hz (always publishing, even indoors) |
| Encoder odometry | 10 Hz, ~90 ticks/m, ±10% per-leg |
| EKF output | 5 Hz, fuses encoders + IMU (two_d_mode) |
| Waypoint navigation | Proportional control, 15 cm tolerance, 0.15 rad orientation |
| Forward speed | 0.3 m/s max (was 0.15) |
| Turn-in-place threshold | 0.8 rad (was 0.5) |
| Angular gain | 0.5 (was 0.8; underdamped heading control fix, 18 Nov) |
| Motor PWM floor | 0.30 (was 0.25; compensates worn front brushes, 25 Nov) |
| Emergency stop | Motor-level cut-off, 30 cm threshold, pause-resume |
| Emergency stop threshold | 30 cm (2 consecutive close readings to trigger, ~10 clear readings ~1 s to release) |
| Ultrasonic node CPU | ~31% (rolling-median + 0.02 s echo timeout; was ~82% before 27 Nov fix) |
| AI trigger (autonomous) | Event-driven on `/waypoint/reached` |
| AI trigger (manual) | On-demand via `/ai/scan_trigger` (dashboard button) |
| Scan handshake | `/waypoint/reached` → classify → `/waypoint/scan_done` → resume |
| Frame sharing | `/tmp/latest_frame.jpg` (avoids camera contention) |
| AI preprocessing | Feed `[0, 255]` float — model's baked-in `preprocess_input` handles normalization (was `[-1, 1]` manual, caused double-preprocessing bug) |
| Results log | Atomic JSON write to `dashboard/data/results.json` |
| Dashboard | Flask + roslib.js + Leaflet + OpenStreetMap |
| Web drive | rosbridge WebSocket, /cmd_vel at 10 Hz |
| QoS | Explicit RELIABLE + VOLATILE + KEEP_LAST/10 on /cmd_vel |
| Watchdog | Latch fix — stops once on timeout, resets on new cmd_vel |
| Navigation accuracy | ~5 cm over 1 m distance |

---

## Project Timeline

| Milestone | Date |
| --- | --- |
| Chassis printed + assembled | 28 Sep 2026 |
| AI pipeline working | 22 Sep 2026 |
| Electronics + live inference | 30 Sep 2026 |
| Model retrained (domain-gap fix) | 1 Oct 2026 |
| 4-wheel drive verified | 3 Oct 2026 |
| Web drive + bringup launch | 6 Oct 2026 |
| Encoder odometry complete | 7 Oct 2026 |
| Sensor stack complete (IMU + GPS) | 8 Oct 2026 |
| Mission Control dashboard live | 9 Oct 2026 |
| EKF + indoor waypoint navigation | 12 Oct 2026 |
| Ultrasonic emergency stop | 14 Oct 2026 |
| Emergency stop hardening v2 | 22 Oct 2026 |
| AI-waypoint integration | 28 Oct 2026 |
| **Working autonomous nav + AI scan** | **29 Oct 2026** |
| Manual AI Scan mode + normalization fix | 2 Nov 2026 |
| Dashboard v2 + camera proxy auto-reconnect | 3 Nov 2026 |
| Camera lag resolved (proxy auto-reconnect) | 3 Nov 2026 |
| Three root causes fixed (PWM, EKF yaw, ultrasonic 5V) | 10 Nov 2026 |
| AI model retrained at 95.1% val (RTX 5050/WSL2) | 12 Nov 2026 |
| AI pipeline fixed end-to-end (double-preprocessing bug) | 14 Nov 2026 |
| **Navigation verified end-to-end (3.19 m, 0.12 m arrival)** | **18 Nov 2026** |
| systemd autostart + mDNS + lgpio fix | 20 Nov 2026 |
| 5-run waypoint accuracy (mean 9.8 ± 1.9 cm) + box test | 24 Nov 2026 |
| **Final report submitted (all chapters + feedback)** | **25 Nov 2026** |
| Motor brush fix (min_pwm 0.30) + camera lag diagnosed | 25 Nov 2026 |
| Ultrasonic timer fix (82%→31% CPU) + camera 640×480 | 27 Nov 2026 |
| Demo videos recorded (3 demos × 2 POV) | 28–29 Nov 2026 |
| **Presentation slides complete** | **30 Nov 2026** |
| **Viva** | 2 Dec 2026 |
| Multi-waypoint mission with plant photos | *Future Work* |
| Field-test waypoint accuracy | *Future Work* |
| ADS1115 battery monitor | *Future Work* |

---

*Yvette Lee EnQi (25034155) — Graduation Project, 2026*
