Point your browser to `localhost:1880/ui` to see the current state of the display. You should see something like this:  

![image](https://user-images.githubusercontent.com/28925186/142272974-0541b508-c58b-46e3-b9bd-703363ab88c3.png) 

Well, a few things are missing. The project is called ClockDisplay but there's no clock! No day and date. The inside temperatures aren't displaying. There is a weather forecast but probably not for your location. And no Pokemon of the Day. 👎  

### Clock

The problem with the clock is that Node Red doesn't know how to find the images to display the clock face and hands. We'll need to edit the Node Red settings file to change this.

In your terminal window type this command:  

`nano ~/.node-red/settings.js` 

Scroll down quite a ways until you see this section: 

![image](https://user-images.githubusercontent.com/28925186/142275193-f77011e7-524b-4cda-9de8-c8409ce470ed.png)

Change the _httpStatic_ line to look like this:

![image](https://user-images.githubusercontent.com/28925186/142278123-bbeb8218-a3c8-4c25-90b2-a9b579b5c58c.png)  

Hit ctrl-X and follow the steps to save the file.

Now you need to restart Node red. You can use the `sudo systemctl restart nodered.service` command to do this.

After a few seconds if you refresh your browser you should see something more like this:  

![image](https://user-images.githubusercontent.com/28925186/142279316-a665e167-cadb-4ad7-ba51-365b6c645eaa.png)  

A clock! On to the next item.  

### Day and Date  

This one is simpler. The Day and Date only updates at midnight every day. But we can force it to update if we want. If you go back to `localhost:1880` and click on the Clock flow tab you should see this:  

![image](https://user-images.githubusercontent.com/28925186/142283074-74e14d49-9121-43fc-a8b0-af96d7b307be.png)  

You see one of the nodes is labelled 'At midnight'. There is a button on the left of that node. Click on that button and that will trigger the flow to update the day and date.  

![image](https://user-images.githubusercontent.com/28925186/142283730-538b099a-62bc-44f6-8a5c-9014232e6c35.png)  

### Pokemon of the day  

This is similar to the Day and Date. It only updates at midnight.  

If you click on the Pokemon flow tab you'll see a node labelled 'timer'. Click on the button next to that node to trigger an update of the Pokemon of the Day.  

### Indoor temperatures  

This feature relies on temperature sensors that communicate over your WiFi network using a protocol called MQTT. You probably don't have these sensors. If you do have similar sensors in your home you can probably figure out how to modify the nodes on the Sensors flow tab. Otherwise you'll probably want to disable this flow tab. 

To do this use the info menu on the right.

![image](https://user-images.githubusercontent.com/28925186/142285645-5e5d44a7-88f5-4165-9d6f-38946e597533.png)  

That's it! You should now have a display that looks something like this:  

![image](https://user-images.githubusercontent.com/28925186/142285983-a95186c0-b133-41d0-8f59-f8c9d67bcaf0.png)





 






