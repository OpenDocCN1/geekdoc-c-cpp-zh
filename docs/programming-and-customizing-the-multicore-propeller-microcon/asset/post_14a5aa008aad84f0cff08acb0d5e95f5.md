

![](img/f49ac5502ff0e4268887508723e34748_366_0.png)

The Excel spreadsheet contains a column for the converted pressure sensor from kilo-pascals to altitude in meters above sea level. Now that we have this pressure converted, we can compare it to the GPS-reported altitude. Figure 9-12 shows an overlaid plot of the GPS altitude and the pressure sensor altitude.

Notice in Fig. 9-12 how the GPS-reported altitude and the pressure sensor’s measured altitude are closely matched, especially near the end of the dataset. A possible explanation for the beginning of the dataset being mismatched is that when data collection had begun, the GPS was still acquiring and locking onto more satellites. As the receiver found these other satellites, its positional accuracy increased. One interesting experiment you might try is to adjust the spreadsheet cell containing the local region’s air pressure. Notice how the overall altitude drops or rises when modifying this cell—this shows how important it is that airplanes receive the correct pressure information from the airport.

### Plotting GPS Tracks

In addition to altitude, we have a number of other fields we can plot. We could plot the temperature reported from the pressure sensor over time or the number of satellites the GPS was locked onto. Probably the most interesting plot comes from plotting the GPS location tracks. A great Web site that assists with plotting GPS tracks is located at www.gpsvisualizer.com.

The GPS Visualizer Web site is a free do-it-yourself mapping Web site that allows users to upload their waypoint tracks and plot the data overlaid onto a number of different maps, including aerial photos, U.S. Geological Survey (USGS) topographical maps, county outlines, satellite photos, and much more. Data is uploaded as either plaintext (tab-delimited or comma-delimited) or Excel spreadsheet data, or you can even copy and paste into an edit box on the Web site.

We are now going to go through a simple step-by-step tutorial on how to format and upload GPS tracking data. For those who do not want to manually format their data or who want to skip to the plotting section, we have supplied preformatted comma-separated values (CSV) files located here:

```
Chapter_09/Source/Logs/GPSVisualizer_Lat_Long.csv
```

The GPS Visualizer Web site accepts many different data types, but we will choose to stick with a simple ASCII comma-separated file. In order for the GPS Visualizer Web site to correlate each column of data with its respective type, there needs to be a header row at the top. For example, to plot a simple GPS latitude/longitude track, we need the first row to look like the following:

```
Type, Latitude, Longitude
```

Capitalization and order do not matter as long as the data on subsequent lines follow the same order. The latitude and longitude fields need to be in decimal degrees, and the type field needs to contain the letter “T,” which stands for “track.”

- Organize your data in an Excel spreadsheet.

Next we need to copy the data from the Excel spreadsheet to the CSV file. When creating the CSV file, you will most likely start off with a separate spreadsheet, and when you are finished, save the output as a comma-separated values file. When you have finished, your file should look similar to the following snippet of data:

```
Type, Latitude, Longitude
T, 30.35233833, -97.90491333
T, 30.35233833, -97.90491333
T, 30.35233833, -97.90491333
T, 30.35233833, -97.90491333
T, 30.35233833, -97.90491333
```

- Save your Excel spreadsheet as a CSV file.

It is now time to load the data into the Web site for display. On the home page, there is an edit box for a file upload (see Fig. 9-13).

![](img/f49ac5502ff0e4268887508723e34748_367_0.png)

Figure 9-13 File upload box.

- Click the Browse button or click in the edit box, and a file browser window will open.
- Navigate and select your CSV file. In the Web site under Choose an output format:, select Google Maps.
- Now click the Go button, and after a few seconds the Web site will update with a GPS track overlaid onto an aerial photograph.

The aerial photograph is an interactive control that allows you to zoom in and out and pan around the GPS track. In the upper-right corner of the map you can select between different map types. You can even save the map and share it with others using another Web site called www.EveryTrail.com.

Now that you have the basics of plotting a GPS track, you can play around with some of the advanced options on the GPS Visualizer Web site. For example, we can add another field to the CSV file that contains the GPS speed. In this case, we would add another header called speed; then when we go to plot the data, the GPS track will be color-coded, as shown in Fig. 9-14. We have created a couple different CSV files with

![](img/f49ac5502ff0e4268887508723e34748_368_0.png)

Figure 9-14 GPS Google Map track with speed.

speed and altitude so that you can try out the advanced options on the GPS Visualizer Web site. The extra CSV files are located here:

Chapter_09/Source/Logs/GPSVisualizer_Lat_Long_Alt.csv

Chapter_09/Source/Logs/GPSVisualizer_Lat_Long_Speed.csv

One more feature of the GPS Visualizer Web site that I would like to point out is that they allow you to export your data as a KMZ or a KML file. KML stands for Keyhole-Markup Language, and it is essentially an XML file with tags recognized by their program. Keyhole Software created a mapping program called Earth Viewer that they sold mostly to the government until they were acquired by Google in 2004. After Google purchased the company, they renamed the software Google Earth and released a free version in 2005. The KML file allows users to input map markers, tracks, pictures, and even moving objects into Google Earth. A KMZ file is Zip-compressed container around the KML file. This means that we can upload our simple ASCII CSV files to the GPS Visualizer Web site and then download a KMZ file for viewing in Google Earth stand-alone software.

## Summary

Throughout this chapter we have covered how to interface a Parallax Propeller to a GPS receiver and a barometric pressure sensor module. By using the Propeller's multicore CPU, we were able to isolate separate execution paths without the need for difficult threading and semaphore locking that you would find on a conventional CPU. This proved especially useful when we communicated with the barometric pressure sensor because of its nonstandard communications protocol. If instead we were to interface this sensor to a traditional single-CPU microcontroller, it would take away precious computation time from the main process in order to service the communications.

In addition to communicating with the sensors, we discussed how to store the log data to a Secure Digital (SD) card. An SD card is ideal for use with embedded processors because of its large capacity in a small footprint. Using Parallax's Object Exchange (OBEX) Web site, we were able to find suitable software that facilitated the complex SD card communication and file system handling.

After completing a test drive, the SD card was removed from the experimental hardware and inserted into a PC for post-analysis. We discussed equations to convert barometric pressure to altitudes and plotted the outputs in both a spreadsheet program and online mapping tools such as www.GPSVisualizer.com.

A number of improvements could be made to this experiment. First, we could always add sensors. We could add a barometric (absolute) pressure sensor, as well as a differential pressure sensor such as the Freescale Semiconductor MPX5050. By using a differential pressure sensor, we can connect a tube to one of the ports on the sensor and point it out toward the front of the car. The second port is a static reference. By measuring the difference between the two pressures, we can compute the speed of the moving sensor. From here, we can add three (or two, depending if you have dual axis) rate gyros and a three-axis accelerometer (Hitchi H48C), and by the time we are done, we would have a full-blown autopilot system with the Propeller at the center.

Changes to the code could include outputting directly to a KML file so that a user could open up the SD card in a file explorer and directly import the track to Google Earth. Another option would be to skip an SD card altogether and connect the Propeller directly to a laptop computer while driving around and streaming the location-based data over a serial port. A program running on the laptop could then receive the data and save to a KML file while Google Earth is configured to automatically check for updates at a specified rate. By doing this, you have essentially created a moving map display!

## Exercises

- 1 Modify the Main_01.spin so that the file extension on the output file is “.csv” instead of “.log.”
- 2 Modify the Main_01.spin such that instead of outputting a comma-separated values file it outputs a KML file for use with Google Earth.
- 3 Add to the NTSC terminal display so that it shows the current logging status, such as “Logging: On/Off.”
- 4 Add a digital compass—for example, the Hitachi HM55B compass module, available from Parallax, and record the logged heading. Then compare the compass’s heading to the GPS’s heading and explain any discrepancies.
- 5 Shine a flashlight onto the barometric pressure sensor and witness the change in pressure recorded. Try varying the intensity of the light by applying a piece of fabric over the flashlight before shining it onto the sensor.

