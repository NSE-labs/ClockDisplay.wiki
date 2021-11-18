You'll want to change the weather information to pertain to your location.

A reminder - this is based on the National Weather Service in the United States. It will only work for locations within the U.S.

### Current conditions

The first step is to locate your closest weather observation station. Go to the National Weather Service site [https://www.weather.gov](https://www.weather.gov).  

Enter your location in the upper left, in this case we'll use Minneapolis as an example.

![image](https://user-images.githubusercontent.com/28925186/142437688-3b5d32fb-8ca3-4858-9002-f24ee9bf1019.png)

Click on 'Go' and you'll see a page with a lot of weather information for your area.  

Look at this section:  

![image](https://user-images.githubusercontent.com/28925186/142439186-6f9d54f2-120b-4fd3-a4d5-1c52a5de9737.png)  

The weather observations come from the station 'Minneapolis, Minneapolis-St. Paul International Airport (KMSP)'. The key information you need is the 'KMSP' which is the station identifier.

Go to the Node Red flow tab labelled 'Weather observations'. Double-click on the node 'Get current observations'.  

Under Properties you'll see a Command item that contains the command  

 `curl -X GET "https://api.weather.gov/stations/KMSN/observations/latest" -H  "accept: application/geo+json"`. 
 
Simply change the KMSN in this command to your local station, in this case KMSP. So the command would now be:  

 `curl -X GET "https://api.weather.gov/stations/KMSP/observations/latest" -H  "accept: application/geo+json"` 

Once you have changed the command click on 'Done'. 

You'll notice that node now has a blue dot in the upper right. That indicates the node has changed but hasn't yet been deployed.  

Now double-click on the text UI node labelled 'Observation time'.  

In the Label property you'll see `<font size="5">Madison</font>`. Change this to your location, in this case:  

`<font size="5">Minneapolis</font>`

Click on 'Done'.

Now you can click on 'Deploy' in the upper right.

You should now see your local observations on the dashboard. But the forecast is still for the wrong location. Let's do that next.

### Forecast
Now lets go to the 'Weather forecast' flow tab in Node Red.

If you double-click on the node labelled 'Get forecast' you'll see it contains the Command  

`curl -X GET "https://api.weather.gov/gridpoints/MKX/37,52/forecast?units=us" -H  "accept: application/geo+json"`  

The key items that we'll need to change are 'MKX' and '37,52'. We'll need to find the correct values for your location.

Start by finding your latitude and longitude values. You can do this on Google Maps by pointing your mouse pointer to your location on the map and right clicking. A window pops up that shows your latitude and longitude in that order.

Now in your web browser enter the address `https://api.weather.gov/points/{lat},{lon}` where {lat} and {lon} are your latitude and longitude.

For example, Minneapolis airport has a latitude and longitude of 44.883148222968224, -93.2176979884783. We'll round this off to  

`https://api.weather.gov/points/44.8831,-93.2177`

When we enter this in our browser we get a screen with a whole lot of information. Scroll down to the Properties section and look for the values for gridID, gridX, and gridY. In our example these are:  

gridID:   "MPX"  
gridX:    109  
gridY:    67  

So now we can go back to the 'Get forecast' node and change the command to

`curl -X GET "https://api.weather.gov/gridpoints/MPX/109,67/forecast?units=us" -H  "accept: application/geo+json"`  

Click on 'Done'.  

Now double-click on the UI text node labelled 'Forecast time'. You'll notice the label is set to  

`<font size="6" color="#ff9900">Brooklyn Forecast</font>`  

Change 'Brooklyn' to your location, in this case Minneapolis.

`<font size="6" color="#ff9900">Minneapolis Forecast</font>`  

Click 'Done' and then 'Deploy'.  

Now your dashboard should show the correct forecast and observations for your location. But the alerts are still wrong. Let's fix that.

### Alerts
Go to the Node Red flow tab 'Weather alerts'.  

Double-click on the node 'Get alerts for local county'. You'll see it contains the command  

`curl -X GET "https://api.weather.gov/alerts/active/zone/WIZ068" -H  "accept: application/geo+json"`  

We need to find the right zone for your county. Once again we use the web address we used above to get gridID, gridX, and gridY. For the Minneapolis airport this is  

`https://api.weather.gov/points/44.8831,-93.2177`  

This time we'll scroll all the way to the bottom of the screen and find a line labelled 'county:'  

county:  https://api.weather.gov/zones/county/MNC053  

In this case the county code is MNC053.  

So back to the 'Get alerts for local county' node. Change the command to include your local county code, for this example  

`curl -X GET "https://api.weather.gov/alerts/active/zone/MNC053" -H  "accept: application/geo+json"`  

Click on 'Done' and 'Deploy'.  

That's it! Your weather display should now be correct for your location.
