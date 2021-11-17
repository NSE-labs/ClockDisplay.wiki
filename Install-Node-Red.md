While it is possible to install Node Red using the `apt install` command in the Raspberry Pi OS, the Node Red site strongly recommends running their script instead.  

First let's make sure we have the necessary tools installed. Open a terminal window on the Pi and type the command:  

`sudo apt install build-essential git curl`  

Chances are these will already be installed and you'll get something that looks like this.  
![image](https://user-images.githubusercontent.com/28925186/142235767-0542b93a-c4fd-4c6a-add8-fbbaeb324c0b.png)  

Now you can enter this command:  

`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`  

This should run the install process. It will ask if you want to proceed, and if you want to load the Pi-specific nodes. Answer 'y' to both questions.  

You should then get a screen that looks like this. Be patient, it takes a while to install.



