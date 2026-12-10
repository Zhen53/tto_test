<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project implements a VGA animated pattern generator using Verilog HDL. It generates VGA synchronization signals and RGB colour outputs to display a continuously changing graphical pattern on a VGA monitor.

The design consists of three main components:

1. VGA Synchronization Generator (hvsync_generator)
- Generates horizontal synchronization (hsync) and vertical synchronization (vsync) signals.
- Maintains horizontal (pix_x) and vertical (pix_y) pixel counters to track the current screen position.
- Generates video_active to determine whether the current pixel is within the visible display area (640 × 480 pixels).
2. Animation Counter
- A 10-bit counter increments on every rising edge of vsync.
- The counter changes the generated pixel pattern over successive frames, creating an animation effect.
- It resets to zero when the active-low reset (rst_n) is asserted.
3. RGB Colour Generation
- The horizontal pixel coordinate is multiplied by the animation counter to generate moving_x.
- Selected bits from moving_x and the vertical pixel coordinate (pix_y) determine the red, green and blue intensity levels.
- RGB outputs are disabled outside the visible display area to ensure that only the active screen region displays colours.

## How to test

The design can be tested using a Verilog simulation or an FPGA/ASIC development platform compatible with the TinyVGA PMOD interface.

Simulation procedure:
1. Compile the top-level module together with hvsync_generator.
2. Generate a clock signal and apply an active-low reset (rst_n = 0) initially.
3. Release the reset (rst_n = 1) and allow the VGA counters to operate.
4. Observe the hsync, vsync, pix_x, pix_y, and RGB signals using a waveform viewer.
5. Verify that:
   - Horizontal and vertical synchronization signals exhibit the expected VGA timing.
   - Pixel coordinates increment correctly across the display.
   - RGB outputs are zero outside the visible display region.
   - The animation counter increments once per frame, changing the displayed colour pattern.
Hardware testing procedure:
1. Connect the TinyVGA PMOD output pins to a compatible VGA interface.
2. Program the design onto the target FPGA or ASIC platform.
3. Connect the VGA output to a compatible monitor.
4. Power up the system and observe the display.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
