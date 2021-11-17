When you finished the previous step you should have ended up on a screen that looks like this: 
 
![image](https://user-images.githubusercontent.com/28925186/142245758-fb522611-a0d2-4a43-9889-591f6659ec46.png)  

Ok, if you didn't follow the directions you can still get this screen using the `Projects->New` selection from the three line (also known as 'hamburger') menu at the top right corner of the browser window.  

Go ahead and click on the Clone Repository button. It will ask you for a Username and Email address. If you have an account on GitHub you should enter your GitHub username and address. If you don't have an account then you can make up a username and use whatever email you want.  

The next page asks for project information. Enter the values below. Note that the options will change as you enter things.  

Project name: Leave blank  
Git repository URL: `https://github.com/NSE-labs/ClockDisplay.git`  
Don't add an SSH key  
Username and Password: Leave blank    
Credentials encryption key: `open`  

Click on 'Clone project'. After it finishes loading should see something like this.  

![image](https://user-images.githubusercontent.com/28925186/142264301-0f7a0576-b8a8-4862-9861-9e3fda603189.png)  

As you can see we have some missing node types. These represent packages we haven't loaded yet. Let's get them loaded.  

In the upper right area of the window you'll see some icons. The first one should be labelled 'i'. It's probably already selected, if not click on that.  

![image](https://user-images.githubusercontent.com/28925186/142253425-95ae1198-1136-4ef5-943d-bce2deedd283.png)  

Look at the line that says ClockDisplay. This is your current project. Next to that you'll see a button with three dots. That's for the project information. Click on that. You should see this screen.  

![image](https://user-images.githubusercontent.com/28925186/142254313-f0786fe1-f614-4766-bd89-5aa5c032dbfd.png)  

Click on 'Dependencies' on the left.  

![image](https://user-images.githubusercontent.com/28925186/142254727-5b1ae523-1ab8-44ce-b1ca-995747dc5802.png)  

Now you see the missing packages. Click on 'install' next to each package.  

Now you end up with this giant mess.  

![image](https://user-images.githubusercontent.com/28925186/142265648-5bbfd0e4-c468-4de7-b2ac-4c21832c2f87.png)  

Don't panic! We need to restart Node Red. You can do that with this command.  

`sudo systemctl restart nodered.service`  

Now refresh your browser. You should see this.  

![image](https://user-images.githubusercontent.com/28925186/142266505-0fe60cf5-95ed-467f-b2bf-ff496a36d2c2.png)  

Congratulations! You now have a copy of the ClockDisplay project running on your Pi. Let's go on to the next step.








