# UAV Edge AI Surveillance System

A distributed autonomous UAV surveillance platform that combines edge AI, computer vision, autonomous navigation, and real-time communication to perform intelligent security monitoring.

---

# Overview

Modern surveillance systems require intelligent decision-making while operating under limited onboard computational resources. Processing every task directly on an unmanned aerial vehicle (UAV) increases hardware requirements, power consumption, and communication bandwidth.

This project presents a distributed UAV surveillance architecture that addresses these challenges by dividing computational tasks between an edge device and a ground station. Lightweight object detection is performed onboard the UAV using a Raspberry Pi 5, while computationally intensive human action recognition is executed on a GPU-equipped ground station. This distributed approach enables efficient resource utilization while maintaining real-time surveillance capabilities.

The system integrates autonomous navigation, edge AI, computer vision, and wireless communication to support intelligent aerial security patrol missions.

---

# Key Features

* Autonomous waypoint-based UAV patrol
* Real-time edge AI object detection
* Distributed AI processing architecture
* GPU-accelerated human action recognition
* Event-triggered video transmission
* Real-time telemetry and communication
* Automated security alert generation
* Modular system architecture

---

# System Architecture

```text
                     Mission Planning
                            │
                            ▼
                Autonomous Navigation
                            │
                            ▼
                    UAV Patrol Mission
                            │
                            ▼
                  Live Camera Stream
                            │
                            ▼
              Edge AI Object Detection
                            │
                Person Detected?
                  │                 │
                 No                Yes
                  │                 │
                  ▼                 ▼
          Continue Patrol    Record Video Clip
                                    │
                                    ▼
                   Remote Video Transmission
                                    │
                                    ▼
                 Ground Station Processing
                                    │
                                    ▼
              Human Action Recognition (X3D)
                                    │
                                    ▼
                  Threat Assessment
                                    │
                                    ▼
                 Security Alert Generation
```

The architecture separates perception, communication, navigation and decision-making into independent modules, allowing each subsystem to be optimized for its specific computational requirements.

---

# System Components

The project is organized into multiple independent repositories, each representing a major subsystem of the surveillance platform.

| Component                              | Description                                                                                                 |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Edge AI Aerial Object Detection        | Performs real-time onboard person detection using YOLOv8 deployed on a Raspberry Pi 5.                      |
| Ground Station Action Recognition      | Uses an X3D neural network to classify human activities from transmitted video clips.                       |
| Remote Video and Data Streaming System | Handles communication between the UAV and ground station, including video streaming and telemetry transfer. |
| UAV Autonomous Navigation              | Manages waypoint generation, mission execution, GPS navigation and autonomous flight operations.            |

---

# Hardware Platform

| Component              | Purpose                           |
| ---------------------- | --------------------------------- |
| Raspberry Pi 5         | Edge AI processing                |
| Pixhawk 4              | Flight control                    |
| USB Camera             | Image acquisition                 |
| GPS Module             | Position estimation               |
| LTE Modem              | Wireless communication            |
| Ground Control Station | Action recognition and monitoring |

---

# Software Stack

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| Python           | Primary programming language    |
| YOLOv8           | Edge object detection           |
| OpenCV           | Image and video processing      |
| PyTorch          | Deep learning framework         |
| PySlowFast (X3D) | Human action recognition        |
| Flask            | Communication framework         |
| MAVLink          | Flight controller communication |
| Mission Planner  | Mission planning and monitoring |

---

# System Workflow

The surveillance system operates through the following sequence:

1. The UAV autonomously follows a predefined waypoint mission.
2. The onboard camera continuously captures live video.
3. The Raspberry Pi performs real-time object detection using a YOLOv8 model.
4. When a person is detected, a short video clip is recorded.
5. The clip and associated metadata are transmitted to the ground station.
6. The ground station preprocesses the received video.
7. An X3D action recognition model classifies the observed human activity.
8. The system evaluates the detected action for potential security threats.
9. If required, an alert is generated for the operator.
10. The UAV continues its autonomous patrol mission.

---

# Engineering Highlights

The project demonstrates several engineering concepts beyond individual AI models, including:

* Distributed AI workload partitioning between edge and ground systems.
* Real-time communication architecture for event-driven surveillance.
* Modular software design enabling independent subsystem development.
* Integration of robotics, embedded systems and artificial intelligence.
* Edge deployment of computer vision models on resource-constrained hardware.
* Autonomous mission execution through waypoint navigation.

---

# Results

The completed platform successfully demonstrated:

* Real-time onboard person detection.
* Autonomous waypoint navigation.
* Event-driven video transmission.
* GPU-based action recognition.
* Automated threat assessment.
* Integration of multiple software and hardware subsystems into a unified surveillance platform.

---

# Repository Breakdown

This project consists of the following repositories:

* **Edge AI Aerial Object Detection** – Real-time object detection using YOLOv8 on Raspberry Pi 5.
* **Ground Station Action Recognition** – Human action recognition using an X3D neural network.
* **Remote Video and Data Streaming System** – Communication framework for video, telemetry and event transmission.
* **UAV Autonomous Navigation** – Waypoint navigation and autonomous mission management.

---

# Future Improvements

Potential future enhancements include:

* Dynamic path replanning
* Multi-object tracking
* Multi-UAV collaboration
* Advanced anomaly detection
* Edge model quantization
* Visual SLAM integration
* Cloud-assisted mission analytics

---

# Repository Contents

```text
UAV-Edge-AI-Surveillance-System
│
├── README.md
├── LICENSE
└── images/
```

The `images/` directory contains project photographs, architecture diagrams, system workflow illustrations and representative output images used throughout this documentation.

---

# License

This project is licensed under the MIT License.

---

# Note

This repository serves as the primary documentation for the UAV Edge AI Surveillance System and provides an overview of its architecture and subsystems. Certain implementation details, training assets, datasets and model weights have been intentionally excluded to protect intellectual property while demonstrating the overall engineering design and system integration approach.
