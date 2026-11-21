# Declaring an event

You declare an event in a class intended to act as an event source. An _event source_ is usually a class that monitors its environment and raises an event when something significant happens.

In the automated factory, an event source could be a class that monitors the temperature of each machine. The temperature-monitoring class would raise a “machine overheating” event if it detects that a machine has exceeded its thermal radiation boundary (that is, it has become too hot).

An event maintains a list of methods to call when it is raised. These methods are sometimes referred to as subscribers. Returning to the automated factory example, these methods should be prepared to handle the “machine overheating” event and take the necessary corrective action: shut down the machines.

You declare an event similarly to how you declare a field. However, because events are intended to be used with delegates, the type of an event must be a delegate, and you must prefix the declaration with the event keyword. Use the following syntax to declare an event:

```
event delegateTypeName eventName;
```

As an example, here’s the StopMachineryDelegate delegate from the automated factory scenario. It has been relocated to a class named TemperatureMonitor, which provides an interface to the various electronic probes monitoring the temperature of the equipment. (This is a more logical place for the event than the Controller class.)

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    ...
}
```

You can define the MachineOverheating event, which will invoke the stopMachineryDelegate, like this:

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}
```

The logic (not shown) in the TemperatureMonitor class raises the MachineOverheating event as necessary. (You’ll see how to raise an event in an upcoming section.) Also, you add methods to an event (a process known as subscribing to the event) rather than add them to the delegate on which the event is based. You’ll look at this aspect of events next.