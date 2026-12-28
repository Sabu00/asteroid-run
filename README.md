<p align="center">
  <img src="media/banner.png" width="100%" alt="Asteroid Run title art: a rocket, asteroids and a black hole in pixel art">
</p>

<h3 align="center">A tilt-controlled space game built entirely in hardware</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Verilog-2b3a67?style=for-the-badge" alt="Verilog">
  <img src="https://img.shields.io/badge/FPGA-Intel_DE1--SoC-b5304a?style=for-the-badge" alt="FPGA: Intel DE1-SoC">
  <img src="https://img.shields.io/badge/Sensor-MPU--6050-d99a2b?style=for-the-badge" alt="Sensor: MPU-6050">
  <img src="https://img.shields.io/badge/Tested_in-ModelSim-6b4a86?style=for-the-badge" alt="Tested in ModelSim">
</p>

<p align="center">
  <a href="#the-hardware">Hardware</a> ·
  <a href="#how-it-fits-together">Design</a> ·
  <a href="#reading-the-sensor">Sensor</a> ·
  <a href="#turning-tilt-into-steering">Steering</a> ·
  <a href="#drawing-the-game">Graphics</a> ·
  <a href="#who-did-what">Credits</a>
</p>

<table align="center">
  <tr>
    <td align="center"><img src="media/gameplay.gif" width="380" alt="Playing Asteroid Run from the start screen to game over"></td>
    <td align="center"><img src="media/full-demo.gif" width="270" alt="The game running on the FPGA board, with the score and boost meter on the board"></td>
  </tr>
  <tr>
    <td align="center"><b>A full run</b></td>
    <td align="center"><b>Live on the board</b></td>
  </tr>
</table>

> ✍️ **WRITE HERE (1-2 sentences):** Why you chose this project. Mention it was the ECE241 final project at U of T, done in a team of two.

<table align="center">
  <tr>
    <td align="center"><h3>60 fps</h3>smooth gameplay</td>
    <td align="center"><h3>1 pixel</h3>drawn every clock</td>
    <td align="center"><h3>0.38 ms</h3>to draw a frame</td>
    <td align="center"><h3>~930 kbit</h3>of art stored on the chip</td>
  </tr>
</table>

> [!NOTE]
> This was a course project, so the source code is private. This page shows how it works instead.

## The hardware

<table align="center">
  <tr>
    <td align="center"><img src="media/controller.jpg" height="280" alt="Handmade controller with the motion sensor in the middle"></td>
    <td align="center"><img src="media/board-and-sensor.jpg" height="280" alt="Motion sensor connected to the DE1-SoC board"></td>
    <td align="center"><img src="media/gpio-wiring.jpg" height="280" alt="Sensor wires on the GPIO header"></td>
  </tr>
  <tr>
    <td align="center"><b>Controller</b></td>
    <td align="center"><b>Sensor and board</b></td>
    <td align="center"><b>Wiring</b></td>
  </tr>
</table>

> ✍️ **WRITE HERE:** How you made the controller and connected the sensor.

<details>
<summary><b>Controls</b></summary>
<br>

| Control | What it does |
|---|---|
| Tilt | Steer |
| <kbd>KEY0</kbd> | Start or restart |
| <kbd>KEY1</kbd> | Boost |
| <kbd>SW0</kbd> up, then <kbd>KEY2</kbd> / <kbd>KEY3</kbd> | Steer right / left with buttons instead |
| <kbd>SW9</kbd> | Reset (hold the controller flat) |

The board's number display shows the score, and its LEDs show the boost meter.

</details>

## How it fits together

```mermaid
flowchart TB
  S[MPU-6050 sensor] <-->|I2C| B[I2C byte controller]
  B <--> M[Sensor controller]
  M -->|X acceleration| F[Tilt filter]
  F -->|steer -3 to 3| P[Ship position]
  K[Boost button] --> BM[Boost meter]
  P --> R[Renderer]
  BM --> R
  R -->|black hole pull| P
  R --> C[Collision check]
  C --> G[Game state]
  R --> X[Screen select]
  G --> X
  X --> V[VGA display]
  R --> SC[Score]
  SC --> H[Number display]

  classDef input fill:#d99a2b,stroke:#8a5c10,color:#1a1a1a
  classDef logic fill:#2b3a67,stroke:#8fa3e0,color:#ffffff
  classDef output fill:#b5304a,stroke:#f0a0ae,color:#ffffff
  class S,K input
  class B,M,F,P,BM,R,C,G,X,SC logic
  class V,H output
```

<p align="center"><sub>🟡 Inputs &nbsp; 🔵 Logic &nbsp; 🔴 Outputs</sub></p>

## Reading the sensor

<img align="right" src="media/sensor-test.gif" width="240" alt="Moving the sensor by hand with live readings on the board">

> ✍️ **WRITE HERE:** How your I2C controller sends and reads one byte: the clock divider, the 4 phases per bit, and why the lines are open-drain.

> ✍️ **WRITE HERE:** The hardest bug you hit here and how you found it.

*Right: testing with the real sensor.*

<br clear="both">

<details>
<summary><b>Simulation:</b> sending and reading bytes over I2C</summary>
<br>

![Simulation of the I2C controller sending and reading bytes](waveforms/i2c_byte.png)

One write, two reads, then a write that gets no reply.

</details>

<details>
<summary><b>Simulation:</b> starting the sensor and reading tilt</summary>
<br>

![Simulation of the full sensor start-up and read loop](waveforms/mpu_ctrl.png)

Checks the sensor's ID (`68`), wakes it up, then keeps reading the X tilt.

</details>

## Turning tilt into steering

> ✍️ **WRITE HERE:** Why raw readings weren't good enough, and how calibration, averaging and the dead zone fix that.

<details>
<summary><b>Simulation:</b> tilt readings becoming steering</summary>
<br>

![Simulation of the tilt filter](waveforms/tilt_filter.png)

The steering value steps from 0 up to 3, back down, then to -3 as the tilt changes.

</details>

## Drawing the game

<p align="center">
  <img src="media/sprites.png" width="420" alt="Game sprites: the ship, two asteroids and a black hole">
</p>

The game draws at 160×120 in 12-bit colour. At one pixel per clock, all 19,200 pixels take about 0.38 ms at 50 MHz.

> ✍️ **WRITE HERE:** How the renderer picks which layer wins for each pixel, and how you made the art.

> ✍️ **WRITE HERE:** What went wrong on screen because image memory answers late, and how you fixed it.

<details>
<summary><b>Simulation:</b> the image memory delay</summary>
<br>

![Simulation showing the memory's one-clock delay](waveforms/rom_delay.png)

Image memory answers late, so the pixel position has to be delayed to match.

</details>

<details>
<summary><b>Simulation:</b> the early renderer</summary>
<br>

![Simulation of the early renderer drawing three frames](waveforms/renderer.png)

The early renderer drawing three small test frames.

</details>

## From first version to final

<table align="center">
  <tr>
    <td align="center"><img src="media/early-prototype.gif" height="380" alt="Early version with a red block steered by the sensor"></td>
    <td align="center"><img src="media/gameplay.jpg" height="380" alt="Final game with the ship, asteroids and planets"></td>
  </tr>
  <tr>
    <td align="center"><b>Before:</b> a red block on a road</td>
    <td align="center"><b>After:</b> Asteroid Run</td>
  </tr>
</table>

## Who did what

> ✍️ **WRITE HERE:** Your parts and your partner's parts. Ask before using their name. The VGA adapter came from the course, so say that too.

## What I learned

> ✍️ **WRITE HERE:** Two or three things, and what you'd do differently.

<p align="center">
  <img src="media/game-over.jpg" width="460" alt="Game over screen with a score of 1051">
</p>
