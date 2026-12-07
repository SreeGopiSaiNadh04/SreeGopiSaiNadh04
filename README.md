<div align="center">

# Sree Gopi Sai Nadh

### Robotics & Automation Student | Aspiring Robotics Engineer

**Focus:** ROS 2 · Autonomous Mobile Robots · SLAM · Nav2 · Gazebo · Multi-Robot Systems

[![GitHub Profile](https://img.shields.io/badge/GitHub-SreeGopiSaiNadh04-0B192C?style=for-the-badge&logo=github&logoColor=06B6D4)](https://github.com/SreeGopiSaiNadh04)
[![Featured Project](https://img.shields.io/badge/Featured_Project-Autonomous_Warehouse_AGV-0891B2?style=for-the-badge&logo=ros&logoColor=white)](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv)

</div>

---

## About

Aspiring **Robotics and Automation Engineer** specializing in **ROS 2**, autonomous mobile robot (AMR) navigation, SLAM, Nav2, Gazebo simulation, and multi-robot fleet coordination. Combining hands-on industrial equipment engineering experience with modular robotics software development, I focus on building structured, testable autonomy pipelines and real-time operator telemetry systems.

---

## Technical Skills

| Domain | Technologies & Tools |
| :--- | :--- |
| **Robotics & Simulation** | ![ROS 2 Humble](https://img.shields.io/badge/ROS_2_Humble-0F2A47?style=flat-square&logo=ros&logoColor=06B6D4) ![Gazebo Classic 11](https://img.shields.io/badge/Gazebo_Classic_11-0F2A47?style=flat-square&logo=gazebo&logoColor=38BDF8) ![Nav2](https://img.shields.io/badge/Nav2-0F2A47?style=flat-square&logo=ros&logoColor=06B6D4) ![SLAM Toolbox](https://img.shields.io/badge/SLAM_Toolbox-0F2A47?style=flat-square) ![Robotics Simulation](https://img.shields.io/badge/Robotics_Simulation_%26_Automation-0F2A47?style=flat-square) |
| **Programming & Embedded** | ![Python](https://img.shields.io/badge/Python-0F2A47?style=flat-square&logo=python&logoColor=38BDF8) ![C++](https://img.shields.io/badge/C++-0F2A47?style=flat-square&logo=cplusplus&logoColor=06B6D4) ![Arduino](https://img.shields.io/badge/Arduino-0F2A47?style=flat-square&logo=arduino&logoColor=38BDF8) |
| **Systems & Tooling** | ![Ubuntu Linux](https://img.shields.io/badge/Ubuntu_%2F_Linux-0F2A47?style=flat-square&logo=ubuntu&logoColor=06B6D4) ![Git & GitHub](https://img.shields.io/badge/Git_%26_GitHub-0F2A47?style=flat-square&logo=git&logoColor=38BDF8) |
| **Web Telemetry UI** | ![React](https://img.shields.io/badge/React-0F2A47?style=flat-square&logo=react&logoColor=06B6D4) ![TypeScript](https://img.shields.io/badge/TypeScript-0F2A47?style=flat-square&logo=typescript&logoColor=38BDF8) |

---

## Featured Project: Autonomous Warehouse AGV with Multi-Robot Fleet Management

**Repository:** [github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv)

> **Simulation Disclosure:** This is a **ROS 2 Humble and Gazebo Classic 11 simulation project**, not a physically deployed AGV. Pallet pickup/attachment (`libgazebo_ros_state.so` kinematic tracking) and battery monitoring/charging (odometry-integrated software model) are both simulated in software.

<p align="center">
  <a href="https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv">
    <img src="https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/raw/main/docs/final_report/report_assets/fleet_multi_agv_map.png" alt="Dual-AGV Fleet Dashboard Overview" width="88%" />
  </a>
</p>

An end-to-end warehouse AMR and multi-robot fleet management simulation operating inside an `18.0 m × 14.0 m` industrial Gazebo environment, supporting preserved Single-AGV mode alongside isolated Dual-AGV (`agv_01` and `agv_02`) execution.

### Key Implemented Capabilities
- **Autonomous Navigation (Nav2):** Global path planning (`NavfnPlanner` + `SimpleSmoother`), `RotationShimController` + `DWBLocalPlanner` (`20.0 Hz`), inflated global/local costmaps (`0.35 m` radius), and automated recovery behaviors.
- **SLAM Mapping & AMCL Localization:** `0.05 m/px` occupancy grid generated via `slam_toolbox` (`362 × 282` cells) and probabilistic localization via `AMCL` over isolated TF trees.
- **LiDAR-Based Obstacle Detection:** Simulated `360`-beam `2D` laser scanner (`10 Hz`, `0.12–12.0 m`) driving both Nav2 costmap obstacle layers and frontend directional proximity alerts.
- **Two-Robot Fleet Management:** Parameterized URDF/Xacro prefixes (`agv_01/`, `agv_02/`), isolated `/agv_01/*` and `/agv_02/*` namespaces, staggered dual Nav2 bringup, centralized dispatch, and `5.0 s` offline robot detection (`fleet_manager`).
- **Traffic & Corridor Coordination:** Atomic all-or-nothing corridor (`5` aisles) and exclusive bay (`4` stations) reservations (`TrafficCoordinator`) resolving conflicts via `WAITING_FOR_TRAFFIC` with `60.0 s` lease timeout recovery.
- **Simulated Pallet Pickup & Delivery:** Range-verified (`<= 1.50 m`) pickup and unloading using Gazebo `GetEntityState` / `SetEntityState` (`40.0 Hz` rear-deck kinematic tracking).
- **Simulated Battery Monitoring & Automatic Charging:** Odometry-integrated discharge (`0.75 %/m` loaded vs. `0.45 %/m` unloaded) with low-battery (`<= 20%`) Home Dock return-for-charge rules that complete loaded deliveries before docking.
- **React Live Monitoring Dashboard:** Real-time browser console built with React and TypeScript over `rosbridge_suite`, displaying dual-AGV map positions, traffic zones, `360°` LiDAR scans, Nav2 costmaps, battery telemetry, and supervisory fleet controls without direct `/cmd_vel` publishing.

<p align="center">
  <img src="https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/raw/main/docs/final_report/report_assets/fleet_agv02_lidar_diagnostics.png" alt="AGV-02 360 LiDAR Scanner and Proximity Diagnostics" width="48%" />
  &nbsp;
  <img src="https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/raw/main/docs/final_report/report_assets/costmap_visualization.png" alt="Nav2 Global and Local Costmaps" width="48%" />
</p>

### Project Documentation
- **Technical Report:** [`PDF`](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/blob/main/docs/final_report/Autonomous_Warehouse_AGV_Technical_Report.pdf) · [`DOCX`](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/blob/main/docs/final_report/Autonomous_Warehouse_AGV_Technical_Report.docx)
- **Engineering Presentation (`16` Slides):** [`PDF`](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/blob/main/docs/presentation/Autonomous_Warehouse_AGV_Presentation.pdf) · [`PPTX`](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/blob/main/docs/presentation/Autonomous_Warehouse_AGV_Presentation.pptx)
- **Architecture & Interfaces:** [`Documentation Index`](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/blob/main/docs/README.md) · [`ROS 2 Interfaces Reference`](https://github.com/SreeGopiSaiNadh04/autonomous-warehouse-agv/blob/main/docs/final_report/project_interfaces.md)

---

## Professional Experience

**Probat India Private Limited**  
**Service Engineer** | *June 2023 – June 2024*
- Performed industrial machinery servicing, preventive maintenance, fault troubleshooting, and production support in operational industrial environments.

---

## Learning & Interests

- Autonomous mobile robotics
- Industrial automation
- ROS 2 development
- Robot navigation and perception
- Embedded systems
- Multi-robot coordination

---

## Connect

- **GitHub:** [https://github.com/SreeGopiSaiNadh04](https://github.com/SreeGopiSaiNadh04)
