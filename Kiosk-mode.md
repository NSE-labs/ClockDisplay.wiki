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

After the Pi reboots it should automatically log in to the desktop.  

Open a terminal window and enter the command  

`nano /home/pi/kiosk.sh`  

Add these lines  
```
#!/bin/bash
xset s noblank
xset s off
xset -dpms
unclutter -idle 0.5 -root &
sed -i 's/"exited_cleanly":false/"exited_cleanly":true/' /home/pi/.config/chromium/Default/Preferences
sed -i 's/"exit_type":"Crashed"/"exit_type":"Normal"/' /home/pi/.config/chromium/Default/Preferences
/usr/bin/chromium-browser --noerrdialogs --disable-infobars --kiosk http:localhost:1880/ui &
while true; do
	sleep 60
done
```  

Hit ctrl-X then Y and Enter to save the file. 

Now enter the command 

`sudo nano /lib/systemd/system/kiosk.service`  

You may need to type the password for the pi user.  

Now enter these lines:

```
[Unit]
Description=Chromium Kiosk
Wants=graphical.target
After=graphical.target

[Service]
Environment=DISPLAY=:0.0
Environment=XAUTHORITY=/home/pi/.Xauthority
Type=simple
ExecStart=/bin/bash /home/pi/kiosk.sh
Restart=on-abort
User=pi
Group=pi

[Install]
WantedBy=graphical.target
```
Hit ctrl-X then Y and Enter to save the file.

Now enter the command  

`sudo systemctl enable kiosk.service`  

That's it! Now you should be able to reboot the Pi and after booting it should eventually display the clock and weather screen. Be patient, it takes some time especially on a slower Raspberry Pi.




