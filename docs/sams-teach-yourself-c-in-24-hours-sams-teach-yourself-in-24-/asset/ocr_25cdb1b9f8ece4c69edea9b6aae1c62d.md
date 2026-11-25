Should the HeatSensor have a reportAlarm() function? All sensors will need the capability to report an alarm. This is a good indication that reportAlarm() should be a virtual member function of Sensor, and that Sensor might be an abstract base class. It is possible that HeatSensor will chain up to Sensor's more general reportAlarm() member function; the overridden function will just fill in the details it is uniquely qualified to supply.

You might want to consider checking out the Addison-Wesley book The Object-Oriented Thought Process, Third Edition (ISBN: 0-672-33016-4), by Matt Weisfeld, for additional information about object-oriented concepts.

# Adding More Classes

When your sensors report an alarm condition, they want to provide a lot of information to the object that phones the police and to the log. It might well be that you want to create a Condition class, whose constructor takes a number of measurements. Depending on the complexity of the measurements, these too might be objects, or they might be simple scalar values such as integers.

It is possible that Condition objects are passed to the central alarm object, or that Condition objects are subclassed into Alarm objects, which themselves know how to take emergency action. Perhaps there is no central object; instead, there might be sensors that know how to create Condition objects. Some Condition objects would know how to log themselves; others might know how to contact the police.

A well-designed, event-driven system need not have a central coordinator. One can imagine the sensors all independently receiving and sending message objects to one another, setting parameters, taking readings, monitoring the house. When a fault is detected, an Alarm object is created that logs the problem—such as by sending a message to the Log object—and takes the appropriate action.

# Event Loops

To simulate such an event-driven system, your program needs to create an event loop. An event loop is typically an infinite loop such as while(true) that gets messages from the operating system (mouse clicks, keyboard presses, and so on) and dispatches them one by one, returning to the loop until an exit condition is satisfied. The SimpleEvent program in Listing 22.1 shows a rudimentary event loop.

# LISTING 22.1 The Full Text of SimpleEvent.cpp

```
1: #include <iostream>
2:
3: class Condition
```