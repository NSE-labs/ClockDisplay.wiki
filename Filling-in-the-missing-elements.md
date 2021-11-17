Point your browser to `localhost:1880/ui` to see the current state of the display. You should see something like this:  

![image](https://user-images.githubusercontent.com/28925186/142272974-0541b508-c58b-46e3-b9bd-703363ab88c3.png) 

Well, a few things are missing. The project is called ClockDisplay but there's no clock! No day and date. The inside temperatures aren't displaying. There is a weather forecast but probably not for your location. And no Pokemon of the Day. 👎  

### Clock

The problem with the clock is that Node Red doesn't know how to find the images to display the clock face and hands. We'll need to edit the Node Red settings file to change this.

In your terminal window type this command:  

`nano ~/.node-red/settings.js` 

Scroll down quite a ways until you see this section: 

![image](https://user-images.githubusercontent.com/28925186/142275193-f77011e7-524b-4cda-9de8-c8409ce470ed.png)




