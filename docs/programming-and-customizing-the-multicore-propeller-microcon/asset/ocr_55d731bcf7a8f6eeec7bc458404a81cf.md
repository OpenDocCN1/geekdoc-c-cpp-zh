# # Main Spin Object

The main Spin object is the code that ties all the sensor collection and logging together, and it runs out of Cog 0 on startup. The main Spin object is responsible for creating and initializing the GPS serial parser object, the barometer pressure sensor object, the TV terminal for display purposes, and the SD card file system object. On top of managing these additional objects, it is continuously reading two input pins that are connected to pushbutton switches that control starting and stopping the SD card file log. By using switches and allowing the user to start, stop, and restart, logging multiple data collections may be achieved on a single SD card. The source code to the main object may be found at the following location:

```
Chapter_09/Source/Main_01.spin
```

We will not be thoroughly explaining each portion of the source code in this chapter; however, it is thoroughly commented for easy understanding. Instead, we will talk about the operation as a whole. Take a look at the flow chart describing the inner workings of the main object in Fig. 9-11.

Referring to Fig. 9-11, the first thing the main Spin object does after startup is to initialize the GPS, barometer, and TV terminal objects. Each of these objects starts a separate cog for execution as they begin their data collecting and TV output operations. The next step is to test whether the Propeller can successfully communicate and read in the FAT16 file system of the attached SD card. This is a reasonable test because the SD card may not be inserted and the user wishes to only watch the TV terminal display.

Now if the SD card was not found, the TV terminal is updated with the message “Failed to mount SD.” After a brief period—enough for users to see the TV terminal message—the screen is cleared and we enter into an infinite loop that reads the current states from the GPS and barometer objects and prints them to the TV terminal. If a user wishes to insert a card after startup, he would need to reset it for the SD mounting test. This would be a good starting place for improving the main object, but I leave that up to you.

If an SD card was found, the directory contents of the SD card in the root folder are read and displayed to the screen. Once again, the execution pauses so that users may read the directory listing, and then the main object enters into an infinite repeat loop. Likewise, when the SD card is not mounted, the GPS and barometer outputs are displayed to the TV terminal. Next the Propeller tests to see if we are currently recording. Remember the user must initiate the recording with a pushbutton switch. If the Propeller is recording, the SD card is written to using a combination of the FSRW methods D$Str (...), D$dec (...), and pflush() {}.

It is most important that we call pflush() after every write to the SD card in our application. This is for the sake of the user in case he or she forgets to stop the recording before ejecting or powering down the system. Without pflush() being called, the file header metadata would not be written to the SD card and a PC’s operating system would not be able to recognize the file length and location without it.

Finally, regardless of whether the data is being recorded, we arrive at the input pushbutton switch test. If the SD card is currently being recorded, we test to see if the