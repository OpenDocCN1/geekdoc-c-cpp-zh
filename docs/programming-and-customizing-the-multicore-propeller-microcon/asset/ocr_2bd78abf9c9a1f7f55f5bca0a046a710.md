speed and altitude so that you can try out the advanced options on the GPS Visualizer Web site. The extra CSV files are located here:

Chapter_09/Source/Logs/GPSVisualizer_Lat_Long_Alt.csv

Chapter_09/Source/Logs/GPSVisualizer_Lat_Long_Speed.csv

One more feature of the GPS Visualizer Web site that I would like to point out is that they allow you to export your data as a KMZ or a KML file. KML stands for Keyhole-Markup Language, and it is essentially an XML file with tags recognized by their program. Keyhole Software created a mapping program called Earth Viewer that they sold mostly to the government until they were acquired by Google in 2004. After Google purchased the company, they renamed the software Google Earth and released a free version in 2005. The KML file allows users to input map markers, tracks, pictures, and even moving objects into Google Earth. A KMZ file is Zip-compressed container around the KML file. This means that we can upload our simple ASCII CSV files to the GPS Visualizer Web site and then download a KMZ file for viewing in Google Earth stand-alone software.

# Summary

Throughout this chapter we have covered how to interface a Parallax Propeller to a GPS receiver and a barometric pressure sensor module. By using the Propeller's multicore CPU, we were able to isolate separate execution paths without the need for difficult threading and semaphore locking that you would find on a conventional CPU. This proved especially useful when we communicated with the barometric pressure sensor because of its nonstandard communications protocol. If instead we were to interface this sensor to a traditional single-CPU microcontroller, it would take away precious computation time from the main process in order to service the communications.

In addition to communicating with the sensors, we discussed how to store the log data to a Secure Digital (SD) card. An SD card is ideal for use with embedded processors because of its large capacity in a small footprint. Using Parallax's Object Exchange (OBEX) Web site, we were able to find suitable software that facilitated the complex SD card communication and file system handling.

After completing a test drive, the SD card was removed from the experimental hardware and inserted into a PC for post-analysis. We discussed equations to convert barometric pressure to altitudes and plotted the outputs in both a spreadsheet program and online mapping tools such as www.GPSVisualizer.com.

A number of improvements could be made to this experiment. First, we could always add sensors. We could add a barometric (absolute) pressure sensor, as well as a differential pressure sensor such as the Freescale Semiconductor MPX5050. By using a differential pressure sensor, we can connect a tube to one of the ports on the sensor and point it out toward the front of the car. The second port is a static reference.