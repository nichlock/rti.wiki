# System Overview

Our device is comprised of three major parts: the dome's physical construction, the driver and LED boards, and the code/GUI.

## Construction
The dome itself is (TODO)

## Hardware

We had a number of requirements of our circuit boards. The driver board needed three seperate 1A channels which could drive 64 LEDs each, which would have an isolated system to trigger a camera shutter. The LED boards had to both sink the 5W of poer from the LEDs and contain three sperated colors. Since these aren't common requirements for consumer-level prototype boards, we designed custom circuit boards for this solution. 

In addition, we had to wire the dome for all 192 LEDs with wiring that was modifiable but that would not comprimise the lighting much. All of that had to fit in a robust and consice form-factor.

### Driver Board

(See [Schematic](../blob/master/hardware/arduino-sheild/MEGA_shield_SCHEMATIC.pdf), [further documentation](Main-Board))

Since not all LED colors will operate at similar amperages, we needed three constant-current drivers on one board. Beyond that, we wanted robust connectors that would handle the maximum voltages and currents our system might see, and isolated camera triggers. For all these needs, we created a custom driver board. This driver board was implemented as a shield for an Arduino Mega.

TODO: image

### LED Board

(See [Schematic](../blob/master/hardware/led-board/LEDBoard_SCHEMATIC.pdf), [further documentation](led-board))

The three LEDs needed to be mounted on the dome on a board that would sink much of their heat. For this, I designed another circtuit board around the same size as the common [star shaped boards](https://www.adafruit.com/product/518), but capable of holding three LEDs in a common-anode configuration, just like 4-lead RGB LEDs. Electrically, this is very simple; the only challenges were in thermal considerations and creating a robust mounting and wiring design.

TODO: images of board, wired and non-wired

These board were not designed for long-term use, and will get very hot after a little while without any active cooling, so try not to run any one LED over 20 seconds.

### Wiring

(See [Schematic](../blob/master/hardware/led-board/array-schematic.pdf), [further documentation](dome-connections))

For our wiring, we chose to create a typical 3-color LED array, common in electronics in the form of RGB arrays (LED displays typically use these). While there are other configurations with lesser hardware requirements, they get extremely complex in wiring and driving, making maintenance more difficult.

## Software and GUI

(See [further documentation](arduino-program), [GUI Guide](gui-guide))

The code for this design was created with the goal of having an intuitive GUI for users who would be primarily non-technical. The capabilities of the code include:

- A multi-page GUI
- Running 'patterns' on the LEDs on the dome with these customizations:
  - Pattern types: 'All Column' Scans (goes through each LED, moving down columns first), 'All Rings' Scans, Individual Rings, and Individual Columns.
  - Skipping a certain ammount LEDs to run faster scans, while keeping the LED locations balanced (ex. running every other LED)
  - On-time
  - Off-time
- A 'profile' system for above settings, stored in non-volatile memory. 
  - Allows the user to pick a profile and run immediately when choosing the above settings.
  - Three profiles for each individual scan type, 12 total.
  - Custom names (see below)
- 'Usable' LED configurations, stored in non-volatile memory.
  - Stores the three LED array configurations, so that if only half an array is actually populated, the system knows about the missing LEDs and can account for them when running scans.
- Shutter controls, stored in non-volatile memory.
  - Multiple settings: delay time before triggering, Active level for shutter (high/low), on time
  - 8 shutter profiles for storing shutter settings, similar to the LED settings profiles above.
  - Custom names (see below)
- Non-volatile storage for all convenience settings, including:
  - Serial baud rate
  - Default color channel
  - Touch position calibration
  - Diagnostics mode
  - Linkable shutters, allowing for all colors to trigger all shutters, instead of individual channel shutters.
- Custom names for all above profiles and for channel colors, set with a GUI touch keyboard so the user doesen't need additional parts.