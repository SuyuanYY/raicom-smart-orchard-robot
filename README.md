# RAICOM Smart Orchard Robot

**2024 RAICOM Smart Orchard Track · Third Prize, Jiangsu Division**

A four-member team from Nanjing Agricultural University built a mobile robot for the Smart Orchard course. The robot followed marked routes, recognised directional signs, and picked fruit props with a six-axis arm.

## My work

I led software development and integration of the vision and electrical control systems.

- **Onboard vision.** Trained, pruned, and tuned YOLOv5 models in PyTorch and deployed them on Jetson Nano with TensorRT.
- **Navigation.** Developed dual-line tracking and directional sign recognition, including upper-edge detection for turn signs.
- **Manipulation and control.** Implemented arm kinematics and pose calculations, and tuned PID parameters for the arm and chassis motors.

## Demonstrations

The clips below are shortened and sped up for viewing.

### Line following and turning

The robot follows the course markings, negotiates a bend, and approaches an orchard row.

![The wheeled robot follows a marked route and turns toward a line of mock orchard trees](demos/line-following-and-turning.gif)

### Fruit pickup

The six-axis arm reaches for an orange fruit prop, closes the gripper, and lifts it from the stand.

![The green robot arm closes its gripper around an orange fruit prop and lifts it](demos/fruit-pickup.gif)

### Competition run

Recorded during the 2024 RAICOM Smart Orchard competition, this clip shows our robot navigating the course.

![The Smart Orchard robot on the marked course during the RAICOM competition](demos/competition-arena-run.gif)
