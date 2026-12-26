[← Back to profile](../README_EN.md)　·　[中文](quadrotor.md)

# Quadrotor attitude control

Test bench　/　PX4 · C++ · MATLAB

<img src="../assets/quadrotor.gif" width="648" alt="Quadrotor attitude illustration">

### Research question

Can a quadrotor track commanded attitudes within a predefined time under disturbances? I use a spherical-joint rig to isolate attitude tracking. The rig restricts translation while allowing roll, pitch and yaw.

### Experiment

- Run a disturbance observer and attitude controller inside PX4.
- Send attitude commands from the ground station and log references, attitude estimates and control inputs.
- Compare each axis in simulation and on the rig. Check torque saturation and slew-rate limits alongside tracking error.

Before comparing tracking curves, I check that each controller has the same torque and slew-rate limits. A controller with more freedom to change its output may appear to track better.

The image is an illustration.
