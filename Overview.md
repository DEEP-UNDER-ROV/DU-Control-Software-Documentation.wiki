# DEEP-UNDER ROV: Autonomous Visual Servoing & Photogrammetry Control System

![ROS 2 Jazzy](https://img.shields.io/badge/ROS2-Jazzy-22314E?style=for-the-badge&logo=ros&logoColor=white)
![ArduSub](https://img.shields.io/badge/ArduSub-SITL-blue?style=for-the-badge)
![Gazebo](https://img.shields.io/badge/Gazebo-Garden-orange?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.12-yellow?style=for-the-badge)

## 🌊 Overview

**DEEP-UNDER ROV** is an advanced autonomous control framework designed for underwater photogrammetry and inspection missions. Built upon **ROS 2 Jazzy Jalisco**, this project implements an **Image-Based Visual Servoing (IBVS)** system that enables a BlueROV2 to autonomously detect, track, and orbit a target of interest (POI) to capture high-quality 3D mapping data.

The system bridges high-level computer vision logic with low-level flight control (ArduSub) via MAVLink, validated in a high-fidelity **Gazebo Garden** physics simulation.

---

## 📸 Visuals & Demo

<img width="2880" height="1800" alt="Screenshot from 2026-01-02 15-04-43" src="https://github.com/user-attachments/assets/51b146cf-bd45-447e-9111-9c5bf19c79a7" />

<img width="2880" height="1800" alt="Screenshot from 2026-01-02 15-08-06" src="https://github.com/user-attachments/assets/ea9d48a0-a576-43e8-993b-d84b6bfa2bd7" />


---

## 🌟 Key Features

### 1. Robust Perception System (`perception_node`)
* **Enhanced HSV Detection:** Utilizes dual-range HSV thresholding combined with morphological dilation to detect objects even in shadowed or low-light underwater conditions.
* **Fighter-Jet HUD:** Provides a real-time graphical overlay showing the target reticle, locking status (Searching/Locked), and pixel error metrics.
* **Debouncing Logic:** Filters out visual noise to prevent "flickering" state changes.

### 2. Intelligent Mission Control (`sar_mission_node`)
* **3D Aggressive Scan:** If the target is lost, the ROV executes a spiral corkscrew maneuver (Yaw + Heave + Sway) to re-acquire the target from all angles.
* **Smart Patience:** Implements a time-based tolerance system that waits (hovers) during momentary visual loss before aborting the mission.
* **Photogrammetry Orbit Mode:** Performs a coordinated "Orbit" maneuver around the target. The robot moves laterally (Sway) while rotating (Yaw) to keep the camera centered, ensuring perfect overlap for 3D reconstruction.

### 3. Physics-Aware Control Logic
* **Anti-Drift Mechanism:** Uses a "Strict Priority" logic. If the ROV drifts away due to centrifugal force, it automatically pauses the orbiting maneuver to prioritize forward thrust (Surge) until the distance is recovered.
* **Coordinate Frame Transformation:** Maps 2D image plane errors directly to 3D body-frame velocity commands ($v_x, v_y, v_z, \omega_z$).

---

## 🏗️ System Architecture

The software operates as a Closed-Loop Control System:

1.  **Gazebo Garden:** Simulates the underwater physics and camera sensor.
2.  **ros_gz_bridge:** Transports raw video data from Gazebo to ROS 2.
3.  **Perception Node:** Analyzes video, extracts the Red Ball centroid, and calculates Error $(x, y, area)$.
4.  **SAR Mission Node:** Calculates P-Control velocity vectors based on error.
5.  **MAVROS:** Converts ROS Twist commands into MAVLink packets.
6.  **ArduSub SITL:** Mixes motor signals and stabilizes the vehicle attitude.