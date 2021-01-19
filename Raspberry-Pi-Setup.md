Raspberry Pi setup

* Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager found at [www.raspberrypi.org/software](https://www.raspberrypi.org/software/).
 
* For headless setup, SSH can be enabled by placing a file named ssh onto the boot partition of the SD card (see [www.raspberrypi.org/documentation/remote-access/ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md))

* install sd card into rpi

* Find raspberry pi's IP address on your router and reserve address. (example used below 192.168.0.25)

* log in using **ssh pi@192.168.0.25**

* run **sudo raspi-config**

* select **update** then **Finish **when done

* To setup passwordless SSH access, copy your public key to rPi (see [www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md):

> Using powershell on Windows 10, execute: **cat ~/.ssh/id_rsa.pub | ssh pi@192.168.0.25 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'**

* Update the OS
> **sudo apt update**

> **sudo apt full-upgrade**


