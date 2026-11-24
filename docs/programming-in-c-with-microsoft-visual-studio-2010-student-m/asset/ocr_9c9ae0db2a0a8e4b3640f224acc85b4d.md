# Lab Scenario

![](bbox=[0.203, 0.153, 0.868, 0.513])

You have been asked to add further features to the measuring devices that log measurement data. The measuring devices take new measurements when they detect a change in the object being measured. These changes may occur at any time. You have been asked to modify the software that drives these devices to trigger an event each time a new measurement is taken. It must be possible to pause the data collection process from the client application, stop receiving measurements, and then later restart the collection process.

The rate at which new measurements are received is variable; therefore, it is not easy to tell whether the device is still functioning. You have been asked to add heartbeat functionality to the devices that fires an event on a regular basis to notify client applications that the device is still working. The heartbeat event should also return a datetime stamp to the client application. The heartbeat interval should be set when the MeasureDataDevice object is created.