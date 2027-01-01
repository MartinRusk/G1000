# Screwed housing: a G1000 you can open again

This folder is a set of changed 3D parts for the G1000 by DKF and mrusk. Everything is held by screws and clips, so you can take it apart to fix a wire or a switch. No glue.

**Thank you, Martin (mrusk), DKF and the FlightSimDIY community.** The design, the boards and the idea are yours, and I have great respect for the work you put into them. I only changed what I ran into while building. I hope it helps others.

![The closed housing seen from behind](images/back-closed.png)

The original files are untouched. Parts that are not in this folder, such as the keys and the single knobs, come from the original design.

- [Parts list (BOM)](BOM.md)
- [STL files](STL)

## Before you start: is this for you?

These parts were made for this set-up:

- **Screen VS104T-004A**, 227.0 x 175.8 x 7.0 mm. It is a little taller than the VS104T-003 in the original parts list, so the bezel sides and the housing are 2.45 mm taller. Do not mix these bezel sides or housing parts with the original ones.
- **Leo Bodnar BBI-64** button boards instead of the Arduino. The center covers have the holes for these boards. With an Arduino you need to make your own holes.

## What changed

| Part | How I built the original | Here |
|---|---|---|
| Bezel | 4 pieces, glued | 4 overlapping corners with M2x8 |
| Screen | not held in place | 2 bars with foam pads press it in place |
| Encoder housings, range joystick | glued in the bezel | ears with screws |
| Double knobs | pressed on the shaft | inner cap screwed on from the front with M2x12 |
| Knob holes | 10.2 mm in the housing | 10.6 mm in the housing and 10.8 mm in the bezel, because the push got stuck |
| Housing halves | not joined | M3x12 at the bottom, 2 M2x5 at the top |
| Back covers | snap tabs | hooks at the bottom, clips at the top, and plates that join the 3 covers |
| Wires | shared opening | a named hole behind every board |
| HDMI and power | loose cables | panel sockets on a plate, with a strain relief inside |

### Encoders with screws

![Encoder housings screwed to the bezel](images/encoders-screwed.png)

### Screen clamped by two bars

![Two clamp bars hold the screen](images/screen-clamp.png)

### Double knobs with a screw in the front

![Screws in the double knob caps](images/knob-cap.png)

### Housing halves that slide on around the wires

![The left housing half goes on](images/box-halves.png)

### Covers joined from the inside

![The three covers with the joining plates](images/covers-inside.png)

### HDMI and power sockets

![The cable plate](images/cable-plate.png)

### BBI-64 boards on the center cover (MFD)

![Two BBI-64 boards on the center cover](images/usb-boards-mfd.png)

## Order of assembly

1. Screw the 4 bezel pieces together.
2. Place the keys, then screw the key boards on.
3. Mount the single encoders. Connect the swap keys to the volume encoders now, you cannot reach those pins later.
4. Mount the range joystick and the 5 double encoders.
5. Lay the screen in and clamp it with the 2 bars. Stop when the foam is squeezed, more force can crack the glass.
6. Test the picture, then plug in the wires.
7. Put the **front-right** housing half on first, then the front-left half. Hold it 12 mm to the outside and slide it in. Left and right are as seen from the front.
8. Join the 3 back covers, feed every wire through its own hole, and close the back with the 4 clips and the 2 side screws.
9. Push the knobs on and screw the double knob caps.

## Printing

Printed in PLA on a Snapmaker U1: 0.2 mm layers, 3 walls, 15 % infill.

- **The STL files lie the way I printed them.** Two exceptions are the display frame and bracket, which lie as in the original plates.
- **White letters:** print the last layers in white. The change is at 10.0 mm for the bezel sides and at 9.4 mm for the top and bottom.
- **Supports:** under the ears and the long side of the encoder housings, under the clamp bars, and under the recessed areas of the bezel sides and bottom.
- **Inner shafts:** print them solid, the cap screw goes into the end.
- **Brim:** 5 to 8 mm on the tall and narrow parts.

## Wiring to the BBI-64

The numbers are BBI-64 inputs. This is only how I did it, you can choose your own order.

| Board | Turn | Push | Other |
|---|---|---|---|
| NAV VOL | 1, 2 | 29 | NAV swap key 42 |
| COM VOL | 3, 4 | 30 | COM swap key 43 |
| HDG | 5, 6 | 31 | |
| NAV | 7, 8, 9, 10 | 32 | |
| COM | 11, 12, 13, 14 | 33 | |
| CRS | 15, 16, 17, 18 | 34 | |
| ALT | 19, 20, 21, 22 | 35 | |
| FMS | 23, 24, 25, 26 | 36 | |
| RANGE | 27, 28 | 37 to 41: push and 4 directions | |
| FMS keys | | | 44 to 49 |
| Softkeys 1 to 12 | | | 50 to 61 |
| Autopilot keys (second BBI-64) | | | 1 to 12 |

Every board also needs a ground wire.

**Known issue:** the encoder boards have no filter against contact bounce. mrusk's Arduino firmware solves that in software, the BBI-64 does not. In my build one click gave 1 to 3 steps, and sometimes a step back, until I filtered the signals with a small X-Plane plugin of my own. It is not part of this folder.

## Status

All parts are printed. The double knob was tested with the wider hole. The complete units are still being assembled, so the full fit is not confirmed yet.

## License

Based on the 3D design (c) by DKF and mrusk, with the original bezel by FlightSimDIY, changed by Michiel Valee. Shared under the same license, [CC BY-NC-SA 4.0](../LICENSE): credit the makers, do not sell it, and share your changes under the same license.
