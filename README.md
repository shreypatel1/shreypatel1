<img src="assets/blueboat-lake.jpg" alt="GT Marine Robotics Group autonomous surface vessel, built on a BlueBoat hull, running a lake field test" width="100%">

# Hi, I'm Shrey Patel

**Mechanical Engineering @ Georgia Tech (Automation & Robotic Systems).** I build autonomous vehicles, from the hull and the kill switch up to the planner, and I'm aiming at aerospace and autonomous systems.

[![Website](https://img.shields.io/badge/Website-shreypatel1.github.io-1f6feb?style=for-the-badge&logo=githubpages&logoColor=white)](https://shreypatel1.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shrey--p-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shrey-p/)
[![IEEE](https://img.shields.io/badge/IEEE-2_SoutheastCon_papers-00629B?style=for-the-badge&logo=ieee&logoColor=white)](https://doi.org/10.1109/SoutheastCon56624.2025.10971505)

## Now

- **RobotX Project Lead & Vehicle Autonomy Responsible Engineer**, GT Marine Robotics Group. Led vehicle autonomy at **RobotX 2026 in Singapore**: multi-sensor, multi-vehicle object tracking and a shared global map for the team's multi-vehicle concept.
- **Undergraduate Research Assistant**, Aerospace Systems Design Laboratory (ASDL). Integrating anemometers and side-scan sonar on an unmanned marine research vehicle and characterizing the network of a BlueBoat-based multi-agent platform.
- **B.S. Mechanical Engineering**, Georgia Tech, graduating **May 2027**.

## What I've built

**Autonomy on the water (GT Marine Robotics, RobotX)**

- **Obstacle-aware path following.** Picked a custom lightweight controller over Nav2 for a sparse buoy field. It inserts avoidance waypoints only where the straight path is blocked (fusing a lidar track manager with a semantic map), smooths corners into circular-arc fillets capped by obstacle clearance and the boat's turn radius, and tracks them with a closed-loop arc follower on ArduPilot Rover via MAVROS.
- **Behavior-tree mission engine.** py_trees, moving to BehaviorTree.CPP + Groot2, wired into ROS 2 perception and control and exposed as ROS 2 actions and services.
- **Three-layer safety system.** On-board e-stop and an RC kill channel each open a relay that cuts thruster and ESC power; an independent Raspberry Pi Zero drives the light tower straight from the kill harness; a software layer halts all autonomy command traffic. Teleop moved to its own RC link, separate from the 950 MHz and 2.4 GHz telemetry networks.
- **Field debugging.** Traced a boat arcing off course to a single ArduPilot parameter (`RC_OPTIONS`) that let an active RC receiver inject inputs in GUIDED mode, and MAVROS dropouts to misconfigured MAVLink endpoints.
- **Hardware and sim.** SolidWorks prop shrouds and electronics enclosures; Gazebo / ROS 2 environments to validate perception and control before deployment.
- **RoboSub 2026.** Slalom detection on the team's AUV, fusing YOLO camera detections with sonar tracks plus geometric validation of pole rows.

**Research**

- **Multi-agent network characterization (ASDL).** Defined network efficiency metrics, wrote ROS 2 loggers for radio signal strength on 950 MHz (Heltec) and 2.4 GHz (MikroTik) links, planned lake test campaigns, and analyzed signal strength against position in MATLAB.
- **Grasping in unstructured scenes (KSU Synergy Robotics Lab).** Led a 3-person team. Iterative 3D PCA + RANSAC shape estimation approximates target geometry from 10k-point stereo point clouds with **under 7% error**, fed by a RealSense D455 + YOLOv11 perception pipeline, tested on a Clearpath Husky with a 7-DOF Kinova arm.

**Industry and competition**

- **Pirelli North America, Smart Manufacturing Intern.** Designed universal tooling for PNCS application in tire assembly that **replaces 10 to 15 size-specific tools**, cutting process variability with no cycle-time penalty.
- **SAE Aero (KSU Aerial Robotics).** Led the payload delivery and recapture mechanism and an AprilTag-based alignment system for precise payload recapture with a VTOL aircraft; Ansys CFD for fuselage drag and lift.

## Publications

1. **S. Patel**, A. Kovarovics, A. M. More, M. Fletcher, C. Chun, M. H. Tanveer, S. Chakravarty, and R. C. Voicu, "Towards autonomous robotic grasping: 3D point cloud analysis with stereo cameras in unpredictable environments," *IEEE SoutheastCon 2025*, Concord, NC, pp. 520-525. [doi:10.1109/SoutheastCon56624.2025.10971505](https://doi.org/10.1109/SoutheastCon56624.2025.10971505)
2. J. Chagoya, **S. Patel**, C. Koduru, A. Kovarovics, M. H. Tanveer, and R. C. Voicu, "Data collection, heat map generation for crack detection using robotic dog fused with FLIR sensor," *IEEE SoutheastCon 2024*, Atlanta, GA, pp. 824-829. [doi:10.1109/SoutheastCon52093.2024.10500184](https://doi.org/10.1109/SoutheastCon52093.2024.10500184)

## Tech stack

[![Tech stack](https://skillicons.dev/icons?i=cpp,py,ros,linux,ubuntu,docker,git,bash,matlab,opencv&perline=10)](https://skillicons.dev)

**Also:** ArduPilot, MAVLink / MAVROS, Gazebo, RViz2, BehaviorTree.CPP, py_trees, PCL, YOLOv11, SolidWorks (CSWA), Ansys CFD, FEA, GD&T, 3D printing.

## Public repos

| Repo | What it is |
| --- | --- |
| [GPS-IMU-Integrated-Navigation-System](https://github.com/shreypatel1/GPS-IMU-Integrated-Navigation-System) | GPS + IMU navigation for a DJI Tello drone, using DJITelloPy and a BN-180 GPS on an Arduino Uno (Python) |
| [grasp-point-calculation](https://github.com/shreypatel1/grasp-point-calculation) | Grasp point calculation from RealSense point clouds (Python) |
| [grasp-point-visuals](https://github.com/shreypatel1/grasp-point-visuals) | Visualization of the grasp point work (Python) |

---

Open to aerospace, robotics and autonomy roles. More at **[shreypatel1.github.io](https://shreypatel1.github.io)**.
