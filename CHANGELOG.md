# Changelog

## 3.6.1

- The robot on the screen now looks like the printed one, in the Studio and in Blockly. It is see-through, so you can follow the lines under it
- Choose the colour of the robot and its tyres to match your own print (Settings, Robot size)
- Fixed: the text box in the Studio now closes when you choose the Move tool

## 3.6.0

- Kids mode has a game: 30 levels in five worlds. Lay out cards to collect shells, get past crabs and jellyfish and reach the goal, on the screen or with the real turtle. New cards: Dance, Swing, Spin, Repeat and Help
- New in the Studio: an eraser in three sizes, or any size you type. Rub out part of a line and keep the rest
- Text along an arc: over or under a circle of the size you choose
- Figures: 49 ready-made drawings of animals, vehicles, nature, things and holidays (under Shapes)
- QR codes for a link, a text or your WiFi (under Templates). Use a dark pen. A code takes roughly 6 to 28 minutes, and a thick pen is faster
- Fixed: the robot now lifts the pen for small gaps. Gaps under 4 mm were drawn straight across before
- Fixed: the canvas in the Studio no longer jumps when the robot leaves home or comes back

## 3.5.0

- Power cut in the middle of a drawing? The robot remembers how far it came. Put it back on the start point, press Continue and it draws the rest. It never starts by itself
- Works without home WiFi: the robot can make its own network, for example at school, at a fair or on holiday. Choose a name and password if several robots share a room
- New WiFi page: shows the robot's address when it is connected, says what went wrong if it is not, and lets you change network at any time (Settings, WiFi settings)
- If your router is slow to start after a power cut, the robot finds its way back to it by itself
- Even smoother curves: about half as many pieces per curve, so the robot runs more evenly

## 3.4.0

- Smooth curves: circles, petals, letters and freehand lines are drawn in one sweep instead of as many short lines with a stop in between. Rounder, and much faster: the sample flower takes 3 minutes instead of 5 min 39 s. Corners stay sharp
- Blockly programs made of many small steps and turns also become smooth curves
- New switch in the Studio (Drawing tab): Smooth curves. On from the start; turn it off to draw line by line
- Short lines are faster too, with smoother starts and stops
- Better time estimates in Blockly and Kids mode: they now follow the robot's own rules

## 3.3.0

- More accurate drawings: rounding to whole motor steps no longer adds up, so long drawings with many curves stay in place and the robot finds its way home better
- Large Blockly programs: the robot now takes the full 4096 steps the page promises
- Safer: other web sites open in your browser can no longer send commands or firmware to the robot
- An update that was cut off can be tried again at once, without restarting the robot
- The Studio and Kids mode use much less battery, also during long drawings
- For your own scripts: commands must now be sent as POST (for example curl -X POST)

## 3.2.1

- Fixed: after choosing your WiFi the first time, the robot's page did not open until the robot was switched off and on. It now restarts by itself

## 3.2.0

- Try TurtleRobot without a robot: the online demo runs the Studio, Kids mode and Blockly in your browser with a simulated robot
- Smaller web pages that load faster from the robot
- Fixed: reloading the Studio while the robot draws no longer shows a false straight line across the drawing

## 3.1.1

- Fixed: the Continue and Stop buttons in the Studio's pen change box were greyed out, so drawings with several colours could not go on

## 3.1.0

- New kids mode (the Kids button, or /kids): draw with crayons, stamps, magic patterns, your name or a surprise picture, drive the turtle, and solve star puzzles with arrow cards
- Kids mode for grown-ups: hold the lock to choose paper, let the turtle read its messages aloud, always start in kids mode or copy a picture to the Studio
- New phone layout for the Studio: the sheet fills the screen, with a menu at the bottom for Draw, Drive, Paper and Settings
- Draw with your finger, zoom with two fingers, and see what is under your finger in a magnifier
- Blockly on the phone: the blocks fill the screen, with a big Run button that turns into Stop
- Sharper drawing canvas on phones and high-resolution screens
- Clicking a shape with Move opens its toolbar
- Opening the Studio on another device no longer changes the paper set on the robot

## 3.0.2

- The robot's page checks for new versions and shows what is new (Settings → System)
- Update now: downloads the new firmware and installs it on the robot in one click; settings and calibration are kept
- Check now button, and a switch to turn the automatic check off

## 3.0.1

- Settings → Wheels: type in the wheel diameter and wheel base directly, with a picture that shows where to measure
- Reset the wheels to the default values with one button
- The calibration tests still set the values for you

## 3.0.0

First public release.

- Drawing studio in the browser: lines, freehand, circles, ellipses, rectangles, triangles, polygons, arcs, smooth curves, stars, spirals, hearts, arrows and rounded rectangles
- Rotate, mirror, scale with handles, exact sizes in mm, snap to grid and points
- Text with single-line pen fonts (incl. å, ä, ö, é, ü, ñ …) and any computer font as outlines
- Fill (lines, zigzag, cross-hatch) and repeat in a grid or a ring
- Templates: mandala, flower, maze, spirograph, turning squares, name plate
- Image, SVG and DXF import; SVG export
- Paper sizes A5–A1 and US Letter/Legal with drawing speed adapted to the paper
- Pen colours, layers and pauses for pen changes
- Smart route planning; the robot backs up instead of turning round when that is faster; turns at full speed
- Time estimate for the whole drawing, including the drive home
- Robot size settings: stays on the paper and drives round virtual walls without touching them
- Blockly Studio with live preview and work-area checks
- Drawing and robot trail survive a page reload
- Firmware updates over WiFi, with a check that refuses the wrong file
