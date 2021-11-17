I've successfully run this project on a Raspberry Pi 2B (with USB wireless adapter), a Raspberry Pi 3B, and a Raspberry Pi 4B. I initially implemented it on a Raspberry Pi Zero W but had trouble with lockups from time to time. I think it is hard to run the Chromium browser and Node Red with the limited memory of the Pi Zero.  

You'll need the Raspberry Pi, a power supply, a micro SD memory card, and a video cable to connect to your monitor. For setup it also helps to have a USB keyboard and mouse. It is possible to do without the keyboard and mouse if you have another computer on your network that you can use to ssh to your Pi, but this requires a few tricks to get ssh enabled on the Pi by editing files on the memory card using your computer.  

I suggest you follow the instructions [here](https://projects.raspberrypi.org/en/projects/raspberry-pi-setting-up/0).

Once you have the operating system up and running, you can make sure you have all the latest updates by opening a terminal window and entering these two commands in this order:  

`sudo apt update`  
`sudo apt upgrade`  

Once those have completed you can restart the pi from the menu or type `sudo reboot` in the terminal window.