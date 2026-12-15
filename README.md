<p align="center">
  <img src="docs/img/studio.jpg" alt="TurtleRobot Studio" width="820">
</p>

<h1 align="center">TurtleRobot 3.0</h1>

<p align="center">
  <b>A 3D-printed drawing robot on an ESP32-C3.</b><br>
  Flash it from your browser, connect it to your WiFi and draw from any phone, tablet or computer.
</p>

<p align="center">
  <a href="https://mikaelmoran.github.io/TurtleRobot3/"><b>⚡ Install the firmware in your browser</b></a> ·
  <a href="https://mikaelmoran.github.io/TurtleRobot3/demo/"><b>Try the demo</b></a> ·
  <a href="https://makerworld.com/en/models/3823886-turtlerobot-v-3"><b>3D model</b></a> ·
  <a href="../../releases/latest">Download</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#help">Help</a>
</p>

---

## What is it?

TurtleRobot is a small robot that drives over a sheet of paper and draws with a real pen. It hosts its own web app, so there is nothing to install: open the robot's page in a browser and start drawing – or program it with blocks.

No robot yet? [Try the demo](https://mikaelmoran.github.io/TurtleRobot3/demo/): the real app in your browser with a simulated robot.

- **Drawing studio** – lines, freehand, circles, rectangles, arcs, smooth curves, stars, spirals, hearts, arrows and text, plus an eraser
- **Figures** – 49 ready-made drawings: animals, vehicles, nature, things and holidays
- **Templates** – mandala, flower, maze, spirograph, turning squares, a name plate and QR codes for a link or your WiFi
- **Text in many fonts** – single-line pen fonts with å, ä, ö, é, ü, ñ and more, or any font on your computer as outlines, straight or along an arc
- **Fill and patterns** – hatch shapes and repeat them in a grid or a ring
- **Images** – import photos, SVG or DXF and turn them into pen lines
- **Smart route** – shortest pen-up route, backs up instead of turning round, and shows the total time before you start
- **Not just paper** – it can draw on flat, level surfaces where the wheels get a grip, like cardboard or wood, up to 1 × 1 metre
- **Paper sizes** – A5 to A1 and US sizes, slower drawing on small paper for clean lines
- **Looks like yours** – the robot on the screen is drawn like the printed one, in the colours you choose
- **Pen colours and layers** – pauses for every pen change
- **Carries on after a power cut** – put it back on the start point, press Continue and it draws the rest
- **Works without home WiFi** – the robot can make its own network, at school, at a fair or on holiday
- **Safety** – knows its own size, stays on the paper and drives round virtual walls
- **Kids mode** – a simpler, playful page for children: crayons, stamps, surprise pictures, driving and a coding game with 30 levels
- **Made for phones too** – draw with your finger, zoom with two, everything within thumb reach
- **Blockly Studio** – learn to code with blocks, with a live preview
- **Updates over WiFi** – no cable needed after the first install

| | |
|---|---|
| ![Route and time](docs/img/route.jpg) | ![Templates](docs/img/templates.jpg) |
| ![Fonts](docs/img/fonts.jpg) | ![Blockly](docs/img/blockly.jpg) |
| ![Figures, text along an arc and a QR code](docs/img/figures.jpg) | ![Fill and repeat](docs/img/fill.jpg) |

## Kids mode

Press **Kids** in the Studio or open `http://turtlebot.local/kids`.

![Kids mode on a phone: drawing with stamps, the turtle drawing the picture, driving with the joystick and a level of the coding game](docs/img/kids.jpg)

- **Draw** – crayons, 16 stamps, magic patterns, your own name and surprise pictures. The turtle asks for a new pen when the colour changes.
- **Drive** – steer with the joystick, put the pen down and draw while you drive, or press Spin, Wiggle and Dance.
- **Code** – a game with 30 levels in five worlds. Lay out cards to collect shells, dance past the crabs, swing past the jellyfish and find the treasure. Play on the screen or let the real turtle drive the level.
- **For grown-ups** – hold the lock and solve a multiplication to choose the paper, have the turtle read its messages aloud, always start in kids mode, or copy the picture to the Studio.

![Kids mode on a tablet](docs/img/kids-tablet.jpg)

## On your phone

The Studio and Blockly have their own phone layout. Add the page to your home screen to open it like an app.

![The Studio on a phone: templates, a drawing in progress, driving and Blockly](docs/img/mobile.jpg)

## Getting started

1. **Print and build** the robot – get the [3D model on MakerWorld](https://makerworld.com/en/models/3823886-turtlerobot-v-3).
2. **Install the firmware** – open the [web installer](https://mikaelmoran.github.io/TurtleRobot3/) in **Chrome or Edge** on a computer, connect the ESP32-C3 with a USB data cable and press **Install TurtleRobot**. Allow *Erase device* the first time.
3. **Connect to WiFi** – on your phone, join the WiFi **`TurtleRobot-AP`**. A page opens (or go to `192.168.4.1`). Choose your home network (2.4 GHz) and enter the password; the page then shows the robot's address. No WiFi? Press **Draw now without home WiFi**.
4. **Open the studio** – go to **http://turtlebot.local** (or the robot's IP address from your router).
5. **Set up** – in *Settings*, set the pen up/down angles, enter the robot's size and run the two calibration tests.
6. **Draw!** – choose the paper size, place the robot on the ⊕ start mark with its nose up and press **Draw!**

## Hardware

| Part | Qty |
|---|---|
| ESP32-C3 SuperMini with its expansion board | 1 |
| 28BYJ-48 5 V stepper motor | 2 |
| ULN2003 stepper driver | 2 |
| Micro servo (SG90 or similar) for the pen | 1 |
| Pen or fine marker | 1 |

![Wiring diagram: ESP32-C3 SuperMini on its expansion board, two ULN2003 drivers with 28BYJ-48 motors and an SG90 pen servo](docs/img/wiring.svg)

| Connection | ESP32-C3 pin |
|---|---|
| Left motor IN1 · IN2 · IN3 · IN4 | GPIO 4 · 3 · 2 · 1 |
| Right motor IN1 · IN2 · IN3 · IN4 | GPIO 5 · 6 · 7 · 8 |
| Pen servo signal | GPIO 10 |
| Drivers and servo power | 5V and GND (the same 5 V that comes in through USB-C) |

The full parts list, print settings and build guide are on the [MakerWorld page](https://makerworld.com/en/models/3823886-turtlerobot-v-3).

## Firmware files

Every [release](../../releases/latest) has:

| File | Use it for |
|---|---|
| `turtlerobot3-x.y.z-factory.bin` | First install over USB. Flash at address `0x0` (the web installer does this for you). |
| `turtlerobot3-x.y.z-ota.bin` | Updates over WiFi by hand: open `http://turtlebot.local/update` and upload it. From 3.0.2 the robot's page finds new versions itself (*Settings → System → Update now*). Settings and calibration are kept. |
| `SHA256SUMS.txt` | Checksums of the files. |

Flashing by hand with esptool:

```
esptool.py --chip esp32c3 write_flash 0x0 turtlerobot3-3.6.1-factory.bin
```

## Help

<details><summary><b>The installer does not find the board</b></summary>

- Use a USB **data** cable and avoid USB hubs.
- Hold the **BOOT** button, plug in the cable, let go, and press Install again.
- Close other programs that use the port (Arduino IDE, PlatformIO, serial monitors).
- Flashing only works in Chrome or Edge on a computer.
</details>

<details><summary><b>The TurtleRobot-AP WiFi does not show up</b></summary>

It appears about 20 seconds after the start, when the robot has no WiFi saved or cannot find it. If the robot does find your home network, open its page there instead. Turn the phone's WiFi off and on to refresh the list: the robot's network can be gone for a few seconds while it looks for your home network.
</details>

<details><summary><b>turtlebot.local does not open</b></summary>

Just chosen your WiFi? Switch the robot off and on again and wait 20 seconds (needed in version 3.2.0 and older).

Be on the same WiFi as the robot and type `http://` (not https). Some Android phones and networks do not support `.local` names – use the robot's IP address from your router's device list instead.
</details>

<details><summary><b>Drawings are the wrong size or circles do not close</b></summary>

Run *Settings → Calibration*: drive 200 mm and enter the measured distance, then turn 360° and enter the real angle. If you already know the wheel diameter and wheel base, you can type them in under *Settings → Wheels*.
</details>

<details><summary><b>A wheel turns the wrong way</b></summary>

Swap that motor's IN1/IN4 and IN2/IN3 wires.
</details>

## License

The firmware is free for personal, non-commercial use and may be shared in its original, unaltered form. See [LICENSE.md](LICENSE.md). The source code is not public.

© 2025 Mikael Morán
