## Flashing the operating system
The first step is to flash a SD with the operating system you will be using. The easiest option is to use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) with the default 32-bit Raspberry Pi OS. If you've never used it before, you can check [this video.](https://youtu.be/ntaXWS8Lk34) Before writing the image, make sure to open the settings to configure the following:
* Set the host name to something you'll remember
* Enable SSH with password authentication
* Set a safe username and password combination
* Configure wireless LAN with your network name and password 


Once the flashing is completing, plug in the SD and connect the Raspberry Pi to a power source to turn it on!
## Choose your workflow
For the rest of the set-up you can choose two ways to work on your Raspberry Pi:
1. By connecting a monitor, keyboard and mouse to the Pi
2. Via VNC

The first option is the more reliable one if your wireless connection is spotty and have the peripherals to spare. Do note though that the Pi Zero only has one USB input, so you'll have to use a USB hub or a all-in-one keyboard + mouse. 

I personally find it more comfortable to use a VNC, but it does take a couple additional steps to set up:
### Setting up a VNC
Make sure the Raspberry Pi is on, and connect to it via SSH using the hostname and username you defined when flashing. If you've never done it before, [check out this guide fore more detailed instructions.](https://www.makeuseof.com/how-to-ssh-into-raspberry-pi-remote/) Once connected, you can write the `sudo raspi-config` command in the terminal to open the configuration menu. Use your arrow keys and Enter to select `Interfacing Options` and then `VNC`. When prompted to enable VNC Server, select yes.

Once this is done, you must reboot your Raspberry Pi. The fastest way is by using the `sudo reboot` command. While it reboots, download and install a VNC Viewer like [RealVNC.](https://www.realvnc.com/en/connect/download/viewer/) Once rebooted, you can open the VNC Viewer and connect to your Pi using the same address and credentials you used previously. If everything was done correctly, the VNC session should start and you will see the Raspberry Pi desktop!
 