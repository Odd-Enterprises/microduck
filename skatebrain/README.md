# skatebrain

> **Experimental.** Brain trained and tested only in simulation (MuJoCo). It has never run on a real Microduck.

A neural network that keeps the **Microduck** (the small duck robot from Pollen Robotics) **standing on a moving skateboard and lets it turn left and right**.
It doesn't kick or climb on: it takes over once the duck is already on the board and it's rolling.

**Try it in the browser:** https://patos-skate.vercel.app (keyboard arrows to turn, ↓ to step down and kick)

## Videos

Before and after, in simulation: the previous brain next to this one.

- [Turning left](video/doblar-izquierda.mp4)
- [Turning right](video/doblar-derecha.mp4)

## What it does and how well

Measured in simulation, with the same physics used in the web version:

| | previous brain | skatebrain |
|---|---|---|
| Turn radius to the left | 2.4–2.8 m | 1.9–2.3 m |
| Turn radius to the right | 2.3–3.1 m | 2.1–2.6 m |
| Two kicks in a row (step down, kick, climb on, keep riding) | — | 8 of 8 starts |

It's not finished:
- in one of three long left-turn runs, it fell after 26 s;
- it only knows a flat floor;
- it was never trained to land on the board from a jump.

## How it's used

`skatebrain.onnx`: input `obs` (n × 67), output `accion` (n × 14). It runs at 50 Hz, with 4 physics steps of 5 ms each.

**It doesn't drive the motors on its own.** It corrects a base brain: Pollen's `velstand`, the one that keeps the duck standing.

```
target position = rest pose + velstand(obs[0:61]) + 0.3 · clip(skatebrain(obs), -4, 4)
```

The result is clipped to ±4 rad, and the motors follow it with the BAM model of the XL330.

**Input (67):**

| indices | what |
|---|---|
| 0–2 | gyroscope of the trunk |
| 3–5 | gravity seen from the trunk |
| 6–19 | joints minus the rest pose (14) |
| 20–33 | joint velocities (14) |
| 34–47 | previous action (14) |
| 48–60 | walking command (zeros on the board) |
| 61–62 | target point 1.2 m ahead, in the board's frame (forward, sideways) |
| 63 | angle error between where it's going and the target point |
| 64 | board tilt × 10 |
| 65 | board speed |
| 66 | a smoothed version of the turn error |

The 14 joints, in order:

- left leg: `left_hip_yaw`, `left_hip_roll`, `left_hip_pitch`, `left_knee`, `left_ankle`;
- head: `neck_pitch`, `head_pitch`, `head_yaw`, `head_roll`;
- right leg: `right_hip_yaw`, `right_hip_roll`, `right_hip_pitch`, `right_knee`, `right_ankle`.

To turn, the target point (61–62) is moved sideways; to go straight, it's left in front.

## How it was trained

It's PPO with MuJoCo on the GPU (mujoco_warp), starting from an earlier riding brain. Besides staying upright, it's rewarded for tilting the board toward the side it should turn. That's what a skater does: the board turns when it tilts. The idea comes from HUSKY ([arXiv 2602.03205](https://arxiv.org/abs/2602.03205)), which does it with a humanoid.

The model and robot belong to Pollen Robotics (Open Duck Mini / Microduck). This repo only adds the skateboard brain.
