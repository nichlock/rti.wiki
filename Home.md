# TODO: Intro about RTIs

# Our Open Source RTI

Many solutions exist for Reflectance Transformation Imagers, but very few designs are affordable and capable of multicolor imaging, which is important for materials transparent in the visible spectrum. [This project](https://hackaday.io/project/11951-affordable-reflectance-transformation-imaging-dome) on Hackaday, for a single-color dome, was the basis for our design.

This repository contains our RTI, and includes:
1. A custom designed Arduino Mega shield to control the dome, which powers a three-color LED matrix and triggers the cameras.
2. Another custom circuit board which holds all three colors of LEDs in a smaller area than if we had three separate boards, allowing for a more compact dome.
3. The program to control the dome, with a serial or GUI control interface.
4. The GUI within the above program, which enables easy control over the whole system with no need for technical knowledge. See more about the GUI on our [system overview page](https://github.com/nichlock/rti/wiki/About-the-System#software-and-gui).