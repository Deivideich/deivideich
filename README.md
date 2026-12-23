# Hi, I'm David Vázquez 👋

**Robotics Engineer · Embedded Systems & Machine Control · Tokyo, Japan 🇯🇵**

I'm a robotics engineer at AIST, where I work on mobile manipulators: hardware integration, perception and autonomous pick and place. My other focus is embedded control for heavy machinery, which is why I started **Open Heavy Machinery**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/divl)
[![Open Heavy Machinery](https://img.shields.io/badge/Open_Heavy_Machinery-Website-orange)](https://open-heavy-machinery.github.io)

## Featured projects

### [Open Heavy Machinery](https://github.com/Open-Heavy-Machinery)

Open tools to develop and test firmware for machines you can't keep at home. A diesel engine or a mobile crane runs in simulation, your controller runs on a real microcontroller, and they talk over a real CAN bus.

I started it with a prototype in C: a diesel engine model and a reference ECU talking over a virtual CAN bus. I now direct and maintain the project.

<a href="https://github.com/Open-Heavy-Machinery/open-crane"><img src="https://raw.githubusercontent.com/Open-Heavy-Machinery/open-crane/main/docs/images/viewer.png" alt="Simulated mobile crane on its outriggers, with its load moment indicator" width="640"></a>

- **[open-crank](https://github.com/Open-Heavy-Machinery/open-crank)**: simulated heavy-duty diesel that speaks SAE J1939, with a reference controller for STM32G4 and automatic pass/fail tests that include fault injection
- **[open-crane](https://github.com/Open-Heavy-Machinery/open-crane)**: mobile crane in MuJoCo with a load moment indicator and a cab you operate from the browser
- **[open-tick](https://github.com/Open-Heavy-Machinery/open-tick)**: the C11 core for timing, scenarios, CAN / CAN FD and an FPGA bridge to a microcontroller's pins
- **[open-rig](https://github.com/Open-Heavy-Machinery/open-rig)**: browser viewer for simulation runs and decoded CAN traffic ([try it](https://open-heavy-machinery.github.io/open-rig/))

`C11` `STM32G4` `CAN / J1939` `Hardware-in-the-loop` `FPGA` `MuJoCo`

### Mobile manipulation at AIST

- **[Autonomous pick and place](https://deivideich.github.io/projects/callm_tokyo.html):** ROS2 pipeline for the CALL-M mobile manipulator, from point cloud perception to grasping and placing with a UR5e arm.
- **[Shelf picking](https://deivideich.github.io/projects/callm_tsukuba.html):** semi-autonomous pipeline for unknown objects in a retail setting, with 30 of 45 picks completed on the real robot. Presented at SII 2026.
- **CEATEC 2026 demo:** a robot arm wraps a chain around a cylinder and places its ring over a metal part, using a diffusion policy trained with [RoboManipBaselines](https://github.com/isri-aist/RoboManipBaselines). I designed the task and the demo, trained the policy and managed the deployment.
- **Humanoid pick and place (in progress):** bringing the same pipeline to a Unitree G1, currently in simulation.

`ROS2` `MoveIt2` `PCL` `UR5e` `Jetson` `Diffusion policy` `MuJoCo`

### [Omnidirectional base for a service robot](https://github.com/RoBorregos/home-custom-base)

Four-wheel mecanum base for [FRIDA](https://github.com/RoBorregos/frida), the RoBorregos robot that competed at RoboCup@Home 2026 in South Korea. I designed the embedded architecture, including CAN communication with the ODrive motor controllers, and built the first Gazebo simulation and Docker setup. The team built and programmed the final base after I graduated.

`Embedded architecture` `CAN` `ODrive` `ROS2` `Gazebo` `Docker`

### [Steering and braking electronics for an autonomous vehicle](https://github.com/vanttec/sdv_embedded)

VantTec project in collaboration with ZF Friedrichshafen. I designed the 4-layer STM32 board (revision C) to control the steering and braking motors over CAN. It was manufactured, but not installed in the vehicle. I also worked with the team on the braking firmware.

`STM32` `CAN` `PCB design`

## Experience

| Role | Where | When |
| --- | --- | --- |
| Robotics Engineer | AIST, Integrated Research Center for Advanced Manufacturing · Tokyo | Sep 2025 – Present |
| Technical Staff | CNRS-AIST Joint Robotics Laboratory · Tsukuba | Oct 2024 – Jan 2025 |
| Electronics Project Manager | [RoBorregos](https://www.roborregos.com) · Monterrey | Nov 2022 – Jun 2025 |
| Electronics Developer | [VantTec](https://www.vanttec.com/) · Monterrey | Apr 2023 – Mar 2024 |

**Competitions:** RoboCup@Home 2024 in Eindhoven · 2nd place in @Home at the Mexican Robotics Tournament, 2024 and 2025

## Publications

- **Development of a semi-autonomous manipulation pipeline for robotic shelf-picking operations.** First author, IEEE/SICE SII 2026
- **Software Toolkit for RoboCup@Home: A Modular and Hierarchical Architecture for Service Robots.** Co-first author, IEEE ICRCA 2026. The ROS2 architecture behind the RoBorregos service robot, tested in competition.

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | C, C++, Python, MATLAB |
| Embedded | STM32, ESP32, FreeRTOS, FPGA |
| Buses | CAN, J1939, I2C, SPI, UART |
| Hardware | KiCad, Altium, multilayer PCBs |
| Robotics | ROS2, Nav2, MoveIt2, Gazebo, MuJoCo, PCL |
| Tools | Docker, Git, Sphinx, Doxygen |

## Education

**B.Eng. in Robotics and Digital Systems**, Tecnológico de Monterrey, 2021 – 2025<br>
EGEL Excellence Performance Award (Ceneval)
