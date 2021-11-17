While it is possible to install Node Red using the `apt install` command in the Raspberry Pi OS, the Node Red site strongly recommends running their script instead.  

First let's make sure we have the necessary tools installed. Open a terminal window on the Pi and type the command (or just copy it from here):  

`sudo apt install build-essential git curl`  

Chances are these will already be installed and you'll get something that looks like this.  
![image](https://user-images.githubusercontent.com/28925186/142235767-0542b93a-c4fd-4c6a-add8-fbbaeb324c0b.png)  

Now you can enter this command:  

`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`  

This should run the install process. It will ask if you want to proceed, and if you want to load the Pi-specific nodes. Answer 'y' to both questions.  

You should then get a screen that looks like this. Be patient, it takes a while to install.

![image](https://user-images.githubusercontent.com/28925186/142238177-749893e0-7a44-450e-b745-254058ada2f3.png)  

Now you can run the command `node-red admin init` and answer the questions as you see below.

![image](https://user-images.githubusercontent.com/28925186/142240241-577f4d5a-263f-40bb-b945-fae6806abeb7.png)  

You should enter this command next to set up Node Red to automatically start when the Pi boots.  

`sudo systemctl enable nodered.service`  

Now you can reboot the Pi. Once the Pi is up and running again you can open your web browser and enter the address `http://localhost:1880`. You should get a screen that looks like this:  

![image](https://user-images.githubusercontent.com/28925186/142242570-90c6f736-d5fc-4a42-aabc-e80ee158a93d.png)  

Congratulations! You've successfully installed Node Red. Go ahead and take the tour of new features. When the tour is complete you'll get a screen welcoming you to the projects feature. **Don't close that window** - we'll cover that in the next step of the instructions.