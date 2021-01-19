Raspberry Pi setup

* Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager found at [www.raspberrypi.org/software](https://www.raspberrypi.org/software/).
 
* create an empty text file named **ssh **to the root directory

* install sd card into rpi

* log in using putty with **pi raspberry **as user/pw

* run **sudo raspi-config**

* select **update** then **Finish **when done

* Copy your public key to rPi:

> **cat ~/.ssh/id_rsa.pub | ssh pi@192.168.X.X 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'**

* Update the OS
> **sudo apt update**

> **sudo apt full-upgrade**

* Install the Mosquitto Broker:
	> **sudo apt install -y mosquitto mosquitto-clients**

* Auto start on boot:
	> **sudo systemctl enable mosquitto.service**
	
* Test the installation:
	> **mosquitto -v ** 
	(Note: sometimes the command mosquitto -v prompts a warning message saying “Error: Address already in use“. That warning message means that your Mosquitto Broker is already running, so don’t worry about that.)

* Edit the mosquito configuration:	
> **sudo nano /etc/mosquitto/mosquitto.conf**

# include_dir /etc/mosquitto/conf.d
allow_anonymous false
password_file /etc/mosquito/pwfile
listener 1883

sudo mosquitto_passwd -c /etc/mosquitto/pwfile argon
(secret)

sudo systemctl status mosquitto
