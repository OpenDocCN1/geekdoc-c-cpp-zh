# # USING CORELOCATION

The main CoreLocation classes are shown in Figure 7-4.

![](bbox=[0.08, 0.17, 0.72, 0.5])

# FIGURE 7-4

CLLocationManager is the class responsible for interfacing with the hardware and a subclass of CLLocationManagerDelegate is required to receive “events” from it.

Delegate classes and methods in the iPhone SDK perform a similar function to event handlers in .NET. The delegate subclass implements certain methods and then gets assigned to a framework class that is responsible for interfacing with the hardware. As data becomes available from the hardware the delegate methods are called on your subclass and your application can respond.

It takes some time (possibly many seconds) to retrieve location information so using a delegate class allows your FinishedLaunching “startup code” to call StartUpdatingLocation() and then continue to run, knowing that when the data becomes available your delegate method will be called for you to process it.

# ## Determining Device Location

The first example in this chapter uses CLLocationManager with custom delegate classes to build an application that displays latitude, longitude, heading, and the nearest address on the screen. CoreLocation does not have any visual classes so to start using it you need to create some regular buttons and labels using Interface Builder. Create a new MonoTouch iPhone application called