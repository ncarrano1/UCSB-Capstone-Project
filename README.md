# VIPER — Visual & Infrared Position Estimation for Reconnaissance

**UCSB Engineering Capstone 2026 · Sponsored by Teledyne FLIR**
**· 1st place, Excellence in Multidisciplinary Engineering — UCSB Capstone Expo**

VIPER is a low-cost, lightweight drone payload that gives search-and-rescue drones two things they usually lack: **infrared imaging** for night operation and **GPS-denied navigation**. It fuses IMU data with visual and infrared camera frames using VIO-SLAM (visual-inertial odometry with simultaneous localization and mapping) to estimate the drone's position and orientation without GPS.  Full design details are confidential and property of Teledyne-FLIR.  

[![VIPER poster, page 1](docs/poster-page-1.jpg)](docs/VIPER_Capstone_Poster.pdf)
[![VIPER poster, page 2](docs/poster-page-2.jpg)](docs/VIPER_Capstone_Poster.pdf)

**[Full-resolution poster (PDF)](docs/VIPER_Capstone_Poster.pdf)**

## Results

| Metric | Value |
| --- | --- |
| Typical position error vs. GPS (~275 m flight) | 3.6 m |
| Vertical RMSE | 0.32 m |
| Camera reprojection error (calibration) | 0.45 px |
| Power draw | 7 W average, 10 W peak |
| Battery / max flight time | 11.1 Wh / ~1 hr |

Position estimates are produced in post-processing by Spectacular AI from data logged on board, then compared against a GPS ground-truth receiver used only for testing.

## System

- **Compute:** Raspberry Pi Compute Module 5 with a 1 TB SSD for flight datasets
- **Sensor hub:** STM32 microcontroller that timestamps sensor data with hardware interrupts and forwards packets to the Pi
- **Sensors:** FLIR Boson infrared camera, global-shutter visual camera, two IMUs (Murata and TDK), altimeter, compass
- **Electronics:** two custom PCBs — a carrier board (compute, storage, power distribution) and a sensor board — joined by a board-to-board connector and powered from a 3S LiPo through 5 V and 3.3 V buck converters and 3.3 V / 1.8 V LDOs
- **Thermal:** custom heat sink validated against simulation to within 5 °C, with thermal vias in the PCB to heat-sink the Boson
- **Mechanical:** 3D-printed housing on a vibration-damped mount

## My contribution

I designed the two-board embedded PCB stack (carrier board and sensor board) and debugged and respun the power system.

## Team

Samina Farheen · Noah Venegas · Wesley Zalvin · Carter Brown · Eugene Antone · Andrew Hariman · Annie Do · Nicholas Carrano · Andrew Mills · William Tu

## Acknowledgements

**UCSB:** Prof. Ilan Ben-Yaacov, Prof. Ted Bennett, Prof. Tyler Susko, Paul Hoff
**Teledyne FLIR:** Ryan Stevenson, Ryan Helling, Jeff Haller, Sylvia Madhow
