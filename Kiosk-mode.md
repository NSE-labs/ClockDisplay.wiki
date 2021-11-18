Now you have your display set up the way you want. But to use it for a wall or tabletop display you'll want your display to fire up automatically in fullscreen mode each time the Pi is booted. This is known as kiosk mode.

Let's start by opening a terminal window on your Pi.

First we'll want the pi user to log in automatically at boot. You may have set up your Pi this way already. If not enter this command:  

`sudo raspi-config`  

1. Select 1 System Options
2. Select S5 Boot/Auto Login
3. Select B4 Desktop Autologin
4. Select OK
5. Select Finish
6. Select Yes to reboot now 





