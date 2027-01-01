# LIMO navigation with reinforcement learning

[العربية](README.ar.md) · [English report](reports/semester-en.pdf) · [التقرير العربي](reports/semester-ar.pdf)

Can a four-wheel robot turn toward a randomly placed goal and reach it within 20 seconds? This semester project trains a **PPO controller in NVIDIA Isaac Lab** to do that on an obstacle-free plane.

![The control loop from simulated robot state to wheel commands](assets/control-loop.png)

## How the robot moves

The simulator places a goal 0.8–1.5 m away in a random direction. At each step, the controller reads six values — distance and bearing to the goal, forward speed, yaw rate, and the previous left and right commands. It sends one wheel speed command to each side. The reward encourages progress and arrival, with a small penalty for time.

The LIMO model in Isaac Sim approximates a 1.5 kg platform with 65 mm wheels. A separate room scene was used to inspect LiDAR, IMU and joint data through ROS 2. During training, the simulator supplied the relative goal directly.

## Training results

The run collected 1,843,200 transitions across 256 parallel environments over 300 PPO iterations.

| Metric | Start | End |
| --- | ---: | ---: |
| Arrival rate | 0% | 100% |
| Mean reward | −0.18 | 14.34 |
| Mean episode length | — | 63 steps (≈2.1 s) |

![Mean reward and arrival rate at selected training iterations](assets/training.png)

An arrival counted when the distance fell **below 15 cm** within 20 seconds. The 100% figure describes the end of training. Independent trials are still needed to check the 10 cm accuracy target and the 0.4 m/s speed limit.

## Project status

- **Completed** — obstacle-free training and inspection of ROS 2 sensor messages.
- **Next this semester** — introduce static obstacles, add laser observations and record collisions, arrivals and timeouts.
- **Graduation Project 1** — evaluate transfer to a physical robot with matching specifications. SLAM integration and comparison with Nav2 remain future work.

## Reading the report

Chapter 3 describes the model, training and results. Appendix B contains code excerpts and Appendix C lists commands used in the project. This repository contains the two reports and selected figures. Running the experiment also requires the original `limo_rl` source, simulation assets and checkpoints, which are not included.

**Mohammad Osama Twati** · Robotics and Intelligent Systems Engineering, Syrian Private University
Supervised by Dr. Louay Saleh and Eng. Sara Hamdan

## Seminar materials

[First report](Osama_Project_Report_V7.docx) · [First presentation](First%20Seminar%20Presentation_v1.pptx) · [Research papers](Research-Papers/)
