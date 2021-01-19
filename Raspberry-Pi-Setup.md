Raspberry Pi setup

* Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager found at [www.raspberrypi.org/software](https://www.raspberrypi.org/software/).
 
* create an empty text file named **ssh **to the root directory (see [www.raspberrypi.org/documentation/remote-access/ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md))

* install sd card into rpi

* log in using putty with **pi raspberry **as user/pw

* run **sudo raspi-config**

* select **update** then **Finish **when done

* To setup Passwordless SSH access ,copy your public key to rPi (see [www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md):

> **cat ~/.ssh/id_rsa.pub | ssh pi@192.168.X.X 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'**

* Update the OS
> **sudo apt update**

> **sudo apt full-upgrade**


