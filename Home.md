Welcome to the BatteryTester wiki!

## Overview

This is a tester for 18650 lithium batteries.
Each tester board has an ESP32 chip that manages the testing functions for two cells. Each tester board communicates with an MQTT broker running on a raspberry Pi. The number of tester boards per test system is limited by the power supply, each tester requires a maximum of 2 amps, so a test jig with 10 boards would require at least a 20 amp 5V power supply and would be able to test 20 cells at a time.

## [Raspberry Pi Setup](https://github.com/ClassicDIY/BatteryTester/wiki/1.-Raspberry-Pi-Setup)

## Images

<p align="center">
  <img src="https://github.com/ClassicDIY/Battery/blob/master/Pictures/PCB_Top.PNG" width="400">

  <img src="https://github.com/ClassicDIY/Battery/blob/master/Pictures/PCB_Bottom.PNG" width="400">

  <img src="https://github.com/ClassicDIY/Battery/blob/master/Pictures/PCB_Photo_Top.jpg" width="400">

  <img src="https://github.com/ClassicDIY/Battery/blob/master/Pictures/PCB_Photo_Bottom.jpg" width="400">
</p>





