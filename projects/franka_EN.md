[← Back to profile](../README_EN.md)　·　[中文](franka.md)

# Franka motion control

In progress　/　ROS 2 · C++ · Gazebo

<img src="../assets/franka.gif" width="648" alt="Franka FR3 arm with a stylus and its illustrated path">

### A concrete question

If the wrist approaches a joint limit while the pen moves across the page, can the shoulder and elbow take over part of the motion without changing the direction of the pen tip?

### Current work

1. Trace joint state reads, control updates and commands in Franka ROS 2 controllers.
2. Use the Jacobian to relate joint velocities to tip velocity. Compare damped least squares with constrained quadratic programming.
3. Convert the remaining joint travel and braking distance into velocity constraints and study how they affect feasible tip speeds.

This is a learning project focused on source code and simulation.

The image is an illustration.
