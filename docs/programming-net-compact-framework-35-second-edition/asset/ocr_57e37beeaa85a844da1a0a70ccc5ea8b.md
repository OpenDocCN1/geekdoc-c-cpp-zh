later. Another disadvantage is that your auto-start program usually has to let another program know of the start or stop event, which leaves you having to pick an interprocess communication technique. The callback approach, which we discuss next, involves more code but ends up providing a more elegant solution than the auto-start approach.

# 9.3.2 The Callback Approach

ActiveSync supports a second notification mechanism, an Advise Sink. This COM-oriented approach involves creating an IDccMan COM object provided by the RAPI libraries. To get a callback, you must create an object that exposes the IDccManSink interface, which gets called when a connection has started or stopped.

ActiveSync uses TCP/IP for its connections. IP networking is so versatile that the IP connection can run on a wide range of physical media, including USB, serial, infrared, and Bluetooth—and, of course, over both wired and wireless networks. For most of the other RAPI operations, the use of TCP/IP is transparent to your application. When you use the callback method for notifications, however, ActiveSync sends you the IP address for the connected device. You can use this IP address to establish a socket connection to a device if you want to establish a direct link to a running program on your device.

Listing 9.12 shows the RapiConnectDetect.cs source file, which has the C# declarations needed for the two interfaces used to detect changes to an ActiveSync connection. This source file is part of FindProgramsOnConnect, the latest installment in our ongoing saga of running programs on a device from a desktop using RAPI. In this episode, our hero automatically starts a search when a device connection is detected. It uses the faster of the two search methods and so provides a complete list of executable programs whenever a device is connected.

# Listing 9.12: RapiConnectDetect.cs for Detecting ActiveSync Connections

```
// Program Name: FindProgramsOnConnect.exe
//
// File Name: RapiConnectDetect.cs - Creates an ActiveSync COM
// object of type IDccMan and an Advise Sink of type IDccManSink
// to detect the start and end of ActiveSync connections
//
// Code from _.NET Compact Framework Programming with C#_
// and _.NET Compact Framework Programming with Visual Basic .NET_
// Authored by Paul Yao and David Durant.
```