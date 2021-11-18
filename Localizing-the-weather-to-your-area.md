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





find your latitude and longitude values. You can do this on Google Maps by pointing your mouse pointer to your location and right clicking. A window pops up that shows your latitude and longitude in that order.

