[← Back to profile](../README_EN.md)　·　[中文](pcb.md)

# PCB defect inspection

Competition　/　GD32H759 · YOLO · ESP32

<img src="../assets/pcb.gif" width="648" alt="Illustration of a PCB inspection scan">

### From capture to sorting

A single photograph is enough to check a detection. Automatic sorting also requires the conveyor, camera and sorting mechanism to stay in sync so that each result belongs to the right board.

- **Inference** — Optimized a YOLO model for deployment on the GD32H759.
- **Local interface** — Displayed defect classes and counts in single-shot and continuous modes.
- **Wireless monitoring** — Used an ESP32 to transmit status and inspection results.

Leaving the automatic inspection screen stops the conveyor and detection loop while keeping the captured background for the next run.

The image is an illustration.
