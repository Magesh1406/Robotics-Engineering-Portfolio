# Cave Scout Bot — 6-Wheel Autonomous Rover with Human Clearance Detection

## Overview
The submitted project report describes an intelligent six-wheel autonomous rover designed to assess whether a passage is suitable for human traversal, rather than relying only on basic obstacle avoidance. The report identifies search and rescue, industrial automation in confined spaces and assistive mobility as potential application areas.

## System architecture
The report describes a distributed processing architecture:
- **Arduino Uno:** high-frequency ultrasonic sensor acquisition and motor control.
- **ESP32-CAM:** clearance calculations, navigation logic, camera streaming and wireless communication.
- **I²C:** communication pathway between the Arduino Uno and ESP32-CAM.
- **Web interface:** remote monitoring, live camera feed, sensor/system status and manual/autonomous control.
- **MicroSD:** operational logging of sensor readings, navigation decisions, system states and error conditions.

## Hardware described in the report

| Component | Role |
|---|---|
| ESP32-CAM (AI-Thinker) | Camera, wireless communication and higher-level processing |
| Arduino Uno | Real-time sensor acquisition and motor control |
| 4 × HC-SR04 ultrasonic sensors | Front, left, right and top clearance measurements |
| 2 × L298N motor drivers | Motor direction and PWM speed control |
| 6 × DC geared motors | Three motors per side for rover drive |

## Human-clearance detection
The report describes user-configurable human dimensions and safety margins. It evaluates:
1. **Lateral clearance:** available passage width against required human width plus safety margins.
2. **Vertical clearance:** overhead space against the entered human height.
3. **Forward clearance:** stopping distance and manoeuvring space ahead.

The report also describes adaptive thresholding that considers rover speed, direction and acceleration.

## Navigation and safety
The described navigation strategy evaluates candidate paths against clearance constraints, compares left/right readings and uses recent sensor history. Safety mechanisms include sensor validation, motor/system health checks, warning and safe modes, emergency-stop handling and power monitoring.

## Reported performance
The report abstract states **95% clearance-detection accuracy** and **response times below 200 ms**. These are figures reported in the submitted report. Include the test setup, sample count, measurement method and raw results if you want reviewers to independently assess these figures.

## Technology summary
ESP32-CAM · Arduino Uno · HC-SR04 · L298N · I²C · PWM · Wi-Fi · microSD · Embedded C/C++ · Web dashboard

## Evidence
- `documentation/Cave_Scout_Bot_Human_Clearance_Detection_Report.pdf` — submitted project report.
- `images/` — add actual rover, sensor placement and prototype photographs.
- `videos/` — add a short demonstration of sensing, movement and dashboard operation.
- `hardware/` — add bill of materials and component notes.
- `software/` — add firmware and web-interface source code.
- `circuit-diagrams/` — add wiring and interconnection diagrams.

## Development status
Update this section with the features physically implemented and tested. Distinguish demonstrated functionality from proposed design features in the report. Do not publish credentials or code you do not have permission to share.
