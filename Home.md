Welcome to the open source RTI wiki!

This wiki contains documentation on the design files contained in the repository.

# Open Source RTI

Many solutions exist for Reflectance Transformation Imagers, but very few designs are affordable and capable of multicolor imaging, which is important for materials transparent in the visible spectrum. This [Hackaday article](https://hackaday.io/project/11951-affordable-reflectance-transformation-imaging-dome) documents the project we used as a starting point for our design.

This repository contains our implementation of that design, including:
1. A custom designed Arduino Mega shield with all the electronics from the original design, plus optically isolated camera shutter triggers.
2. Another custom circuit board which holds all three colors of LEDs in a smaller area than if we had three seperate boards, allowing for a more compact dome.
3. The program to control the above shield with a serial or GUI control interface
4. The GUI within the above program, which enables easy control over the whole system. Contains options for different patterns, speeds, LED configurations, camera shutter controls, and general settings.