# skatebrain

### A tiny robot learning to ride a skateboard

<!-- VIDEO -->

https://github.com/user-attachments/assets/873bcba6-4167-41e7-9d24-553c053401c6

![skatebrain 1](skatebrain/video/part1.gif)
![skatebrain 2](skatebrain/video/part2.gif)
![skatebrain 3](skatebrain/video/part3.gif)
![skatebrain 4](skatebrain/video/part4.gif)

[Watch video](https://youtu.be/s5fWKRR41pA)

**skatebrain** is a neural network that rides a skateboard with the **Microduck**: a duck-shaped robot, as tall as a hand, from [Pollen Robotics](https://www.pollen-robotics.com/) (Open Duck Mini). Nobody animated it frame by frame and it isn't remote-controlled joint by joint. The network looks at what the body feels (gyroscope, joint positions, how fast the board is going) and decides 50 times per second how to move its 14 motors.

> ⚠️ **Experimental.** Everything happens in simulation, with real physics (MuJoCo): weights, friction, motors that heat up and lose force. It has never run on a real robot. It falls quite a lot.

## What it does

The full cycle of a skater, at robot scale:

1. **Kick.** One foot on the board, the other pushes off the floor.
2. **Climb on.** When the board has enough speed, it brings the kicking foot up and turns sideways, the way you ride a skateboard.
3. **Ride and turn.** It leans its weight to one side so the board tilts and turns, just like a person.
4. **Step down to kick again,** and the cycle starts over.

**You can drive it in the browser:** https://patos-skate.vercel.app. The arrows turn and ↓ steps down to kick.

## How it learned

A robot this small has no balance to spare: a 2 cm bump or a bad step throws it off the board.

- **First, with help.** In training it had invisible "hands": forces that held the body while it learned to climb on and stay up. They weakened little by little until it could do it alone. In the final brain the hands only appear for an instant, right after it climbs on.
- **Trial and error by the thousand.** Thousands of ducks trained at the same time on the GPU, each with its own board. Each one gets points for staying up, going where it's told and not dragging its feet, and loses points when it falls (reinforcement learning, PPO).
- **Turning like a skater.** The last step was rewarding it for tilting the board toward the side it has to turn, instead of forcing the turn. The idea comes from a humanoid that learned to skate ([HUSKY, arXiv 2602.03205](https://arxiv.org/abs/2602.03205)).

## How well it does

Measured in simulation, against the previous brain:

| | before | **skatebrain** |
|---|---|---|
| Tightest turn to the left | 2.4–2.8 m radius | **1.9–2.3 m** |
| Tightest turn to the right | 2.3–3.1 m radius | **2.1–2.6 m** |
| Step down, kick, climb on again and keep riding, twice in a row | — | **8 of 8 starts** |

What it can't do yet:

- **Stay up for long:** in one of three long left-turn runs it fell after 26 s.
- **Uneven floor:** it only knows a flat one.
- **Land from a jump:** it has never practiced landing on the board.
- **Jump while on the board.**

## Videos

- The film at the top was recorded in Unreal Engine with the robot's real physics, in a photo studio.
- Before and after on turns, previous brain next to this one: [left](skatebrain/video/doblar-izquierda.mp4) · [right](skatebrain/video/doblar-derecha.mp4).

---

## For anyone who wants to use it

[`skatebrain/skatebrain.onnx`](skatebrain/skatebrain.onnx): input `obs` (n × 67), output `accion` (n × 14). It runs at 50 Hz, with 4 physics steps of 5 ms each.

**It doesn't drive the motors on its own.** It corrects Pollen's base brain (`velstand`, the one that keeps the duck standing):

```
target position = rest pose + velstand(obs[0:61]) + 0.3 · clip(skatebrain(obs), -4, 4)
```

The result is clipped to ±4 rad. The motors follow that position with the BAM model of the Dynamixel XL330.

**Input (67):**

| indices | what |
|---|---|
| 0–2 | gyroscope of the trunk |
| 3–5 | gravity seen from the trunk |
| 6–19 | joints minus the rest pose |
| 20–33 | joint velocities |
| 34–47 | previous action |
| 48–60 | walking command (zeros on the board) |
| 61–62 | target point 1.2 m ahead, in the board's frame (forward, sideways) |
| 63 | angle between where it's going and the target point |
| 64 | board tilt × 10 |
| 65 | board speed |
| 66 | a smoothed version of the turn error |

The 14 joints, in order:

- left leg: `left_hip_yaw`, `left_hip_roll`, `left_hip_pitch`, `left_knee`, `left_ankle`;
- head: `neck_pitch`, `head_pitch`, `head_yaw`, `head_roll`;
- right leg: `right_hip_yaw`, `right_hip_roll`, `right_hip_pitch`, `right_knee`, `right_ankle`.

To turn, the target point (61–62) is moved sideways; to go straight, it's left in front.

The robot and its model belong to Pollen Robotics (Open Duck Mini / Microduck). This repo only adds the skateboard brain.
