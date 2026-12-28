<p align="center">
  <img src="media/banner.png" width="100%" alt="Asteroid Run title art: a rocket, asteroids and a black hole in pixel art">
</p>

<h3 align="center">A tilt-controlled space game built entirely in hardware</h3>

<p align="center">
  <img src="media/badges/verilog.svg" alt="Verilog">
  <img src="media/badges/fpga.svg" alt="FPGA: Intel DE1-SoC">
  <img src="media/badges/sensor.svg" alt="Sensor: MPU-6050">
  <img src="media/badges/modelsim.svg" alt="Tested in ModelSim">
</p>

<p align="center">
  <a href="#hardware">Hardware</a> ·
  <a href="#block-diagram">Block Diagram</a> ·
  <a href="#sensor">Sensor</a> ·
  <a href="#tilt-filter">Tilt Filter</a> ·
  <a href="#renderer">Renderer</a> ·
  <a href="#progress">Progress</a> ·
  <a href="#credits">Credits</a>
</p>

<table align="center">
  <tr>
    <td align="center"><img src="media/gameplay.gif" width="380" alt="Playing Asteroid Run from the start screen to game over"></td>
    <td align="center"><img src="media/full-demo.gif" width="270" alt="The game running on the FPGA board, with the score and boost meter on the board"></td>
  </tr>
  <tr>
    <td align="center"><b>A full run, from start to crash</b></td>
    <td align="center"><b>Running on the DE1-SoC</b></td>
  </tr>
</table>

Asteroid Run was the final project for our digital systems class (ECE241) at the University of Toronto, built in a team of two. We wanted to work with real hardware, so we went with a tilt-controlled game using an MPU-6050 accelerometer. It started as a racing game, but once we began making the sprites, we thought a space racer had much better visual appeal.

<table align="center">
  <tr>
    <td align="center"><h3>60 fps</h3>smooth gameplay</td>
    <td align="center"><h3>1 pixel</h3>drawn every clock</td>
    <td align="center"><h3>0.38 ms</h3>to draw a frame</td>
    <td align="center"><h3>~930 kbit</h3>of art stored on the chip</td>
  </tr>
</table>

> [!NOTE]
> This was a course project and the source code is private.

## Hardware

<table align="center">
  <tr>
    <td align="center"><img src="media/controller.jpg" height="280" alt="Handmade controller with the motion sensor in the middle"></td>
    <td align="center"><img src="media/board-and-sensor.jpg" height="280" alt="Motion sensor connected to the DE1-SoC board"></td>
    <td align="center"><img src="media/gpio-wiring.jpg" height="280" alt="Sensor wires on the GPIO header"></td>
  </tr>
  <tr>
    <td align="center"><b>Our foam board controller</b></td>
    <td align="center"><b>MPU-6050 hooked up to the board</b></td>
    <td align="center"><b>The four wires on the GPIO header</b></td>
  </tr>
</table>

The controller is cut from foam board with an MPU-6050 motion sensor in the middle. Four wires come out the back and connect to the DE1-SoC's GPIO header: power, ground, clock (SCL), and data (SDA).

One tricky part was keeping the wires in full contact with the pins for a whole playthrough. The wires were cheap ones bought off Amazon, so getting them to stay in place was a tedious task, but with enough finicking we got a consistent setup that didn't need constant restarts.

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

The score shows up on the board's hex displays, and the LEDs show how much boost is left.

</details>

## Block Diagram

```mermaid
flowchart TB
  S[MPU-6050 sensor] <--> L1([I2C]) <--> B[I2C byte controller]
  B <--> M[Sensor controller]
  M --- L2([X acceleration]) --> F[Tilt filter]
  F --- L3([steer -3 to 3]) --> P[Ship position]
  K[Boost button] --> BM[Boost meter]
  P --> R[Renderer]
  BM --> R
  R --- L4([black hole pull]) --> P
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
  classDef tag fill:#57606a,stroke:#57606a,color:#ffffff
  class V,H output
  class L1,L2,L3,L4 tag
```

<p align="center"><sub>🟡 Inputs &nbsp; 🔵 Logic &nbsp; 🔴 Outputs</sub></p>

## Sensor

The board uses I2C to communicate with the motion sensor over only two wires. I divide the 50 MHz clock down to 400 kHz and split each bit into four phases: set the data, raise the clock, read the data, lower the clock. With those four phases, the 400 kHz clock turns into a 100 kHz I2C clock.

The lines are open-drain, so the design either pulls the lines low or lets them go. This way, the sensor can use the same data line to reply without both sides trying to drive it at once and interfering.

**Sending one byte, step by step** (click each one)

<details open>
<summary><b>1. Start</b></summary>
<br>

<img src="media/i2c-start.png" width="560" alt="SDA drops while SCL is still high">

SDA drops while SCL is still high. That tells the sensor a message is coming.

</details>

<details>
<summary><b>2. Send one bit</b></summary>
<br>

<img src="media/i2c-bit.png" width="560" alt="One bit split into set, raise, read and lower">

Set the data, raise the clock, read it (yellow dot), lower the clock.

</details>

<details>
<summary><b>3. Repeat for all 8 bits</b></summary>
<br>

<img src="media/i2c-byte.png" width="560" alt="Eight bits, 11010000, sent one after another">

Same four phases for every bit. This byte is `D0`, which is how the board calls the sensor.

</details>

<details>
<summary><b>4. Wait for the reply</b></summary>
<br>

<img src="media/i2c-ack.png" width="560" alt="SDA is held low by the sensor during the ninth bit">

The board lets go of SDA and the sensor pulls it low to say it got the byte. This is the part that never came back in our bug.

</details>

![Simulation of the I2C controller sending and reading bytes](waveforms/i2c_byte.png)

**Simulation, I2C bytes:** One byte is written, two are read back, then one more is written with nothing replying, to make sure a missing acknowledgement gets caught.

![Simulation of the full sensor start-up and read loop](waveforms/mpu_ctrl.png)

**Simulation, sensor startup:** The controller checks the sensor's ID (`68`) to make sure it is really there, wakes it up, then keeps reading the X tilt over and over.

### Hardest bug

The hardest bug we ran into was the wires, and the hardest part of fixing it was realizing the problem wasn't our code. When we first ran the I2C controller, the acknowledgement bit from the sensor would never come back. Initially we thought it was a problem with the startup sequence we wrote for the accelerometer, but after re-reading it carefully, we couldn't find any issues.

We tried our backup sensor, but that one wouldn't even power on. So we swapped out all the wires for new ones and, magically, everything worked perfectly and we could read the sensor output right there on the hex displays of the board.

<p align="center">
  <img src="media/sensor-test.gif" width="300" alt="Moving the sensor by hand with live readings on the board">
</p>
<p align="center"><b>Tilting the sensor by hand and watching the readings change on the board.</b></p>

## Tilt Filter

Raw readings are messy and jitter constantly with an accelerometer at our price range, plus nobody can hold a controller perfectly level. At reset, the current reading is saved as "flat" and is subtracted from every later reading. I also keep a running average that moves a quarter of the way to the new reading each frame, which smooths out the jitter.

Tilts under about 3.5° are ignored so the ship doesn't drift and is easier to control. Larger tilts give faster steering speeds.

<p align="center">
  <img src="media/tilt-filter.gif" width="820" alt="A controller tilting left and right. A graph shows the jittery raw reading and the smoothed line, and the ship moves with the steering value.">
</p>
<p align="center"><b>The jittery raw reading gets smoothed out, then turned into a steering speed. Example readings, slowed down 3x.</b></p>

![Simulation of the tilt filter](waveforms/tilt_filter.png)

**Simulation, tilt to steering:** As the tilt gets bigger, the steering goes from 0 up to 3. It then comes back down and goes to -3 for the other direction.

## Renderer

<p align="center">
  <img src="media/render-layers.gif" width="820" alt="A game frame splitting into five layers: ship, asteroids, black hole, asteroid belts and background. A line goes down through one pixel and stops at the first layer that is not transparent.">
</p>
<p align="center"><b>One frame pulled apart into its five layers. The first one with a colour is what you see.</b></p>

The game draws at 160×120 in 12-bit colour. At one pixel per clock, all 19,200 pixels take about 0.38 ms at 50 MHz.

For every pixel, each layer gives its colour or a transparent colour. The renderer uses the first colour that isn't transparent, going in order: ship, then asteroids, black hole, asteroid belts, then background.

### Sprites

I drew the art in Aseprite and stored it in memory on the chip.

<p align="center">
  <img src="media/sprites.gif" width="820" alt="Animated game sprites: the ship, the ship boosting, a big asteroid, a small asteroid and a spinning black hole">
</p>

### Memory delay

Image memory outputs the pixel colour one clock cycle after you request it, so each colour arrived when the renderer was already on the next pixel. The effect on screen was small but definitely noticeable, since everything was shifted. I fixed it by delaying the pixel's position and write signal by one clock so they line up with the colour coming out of the ROM.

![Simulation showing the memory's one-clock delay](waveforms/rom_delay.png)

**Simulation, memory delay:** The colour (`q`) comes out one clock after its `address`, so it lines up with the delayed copy (`address_d`) instead.

## Progress

<table align="center">
  <tr>
    <td align="center"><img src="media/early-prototype.gif" height="380" alt="Early version with a red block steered by the sensor"></td>
    <td align="center"><img src="media/gameplay.jpg" height="380" alt="Final game with the ship, asteroids and planets"></td>
  </tr>
  <tr>
    <td align="center"><b>Before:</b> a red block on a road, steered by the sensor</td>
    <td align="center"><b>After:</b> the final game</td>
  </tr>
</table>

![Simulation of the early renderer drawing three frames](waveforms/renderer.png)

**Simulation, early renderer:** This is from back when it was still a racing game. It draws three tiny test frames, and when the car moves partway through one, it waits for the next frame to show it.

## Credits

| Who | What |
|---|---|
| **Me** | I2C byte controller, tilt filter, ship steering, boost meter, black hole, asteroids, difficulty levels, pixel art, and the renderer |
| **My partner** | Sensor controller, collision detection, game states, on-screen score, and physical controller |
| **Both of us** | Integration and testing for our own parts |
| **From the course** | VGA adapter |

## Takeaways

- Simulating each part first with testbenches and ModelSim made problems on the board much less frequent, and easier to find when they did appear.
- Timing is super important, and a small misalignment is enough to break the whole picture.
- Next time I would buy better wires and test the hardware on its own first, so we don't spend time looking for a bug in code that already works.

<p align="center">
  <img src="media/game-over.jpg" width="460" alt="Game over screen with a score of 1051">
</p>

<p align="center"><sub>Explainer GIFs and I2C step drawings made with the help of Claude. The pixel art, photos, clips and waveforms are ours.</sub></p>
