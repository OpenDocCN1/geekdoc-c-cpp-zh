+   2. Remove the TODO - Add the HeartBeatInterval property comment, and add a protected integer member named heartBeatIntervalTime.

Your code should resemble the following code example.

```
...
// Heartbeat interval in milliseconds.
protected int heartBeatIntervalTime;
// TODO - Add the HeartBeat event.
...
```

+   3. Add code to implement the public integer property HeartBeatInterval that the IEventEnabledMeasuringDevice interface defines. The property should return the value of the heartBeatIntervalTime member when the get accessor method is called. The property should have a private set accessor method to enable the constructor to set the property.

Your code should resemble the following code example.

```
...
protected int heartBeatIntervalTime;
public int HeartBeatInterval
{
    get
    { return heartBeatIntervalTime;
    }
}
// TODO - Add the HeartBeat event.
...
```

+   4. Remove the TODO - Add the HeartBeat event comment, and add the HeartBeat event that the IEventEnabledMeasuringDevice interface defines.

Your code should resemble the following code example.

```
...
// Event that fires every heartbeat
public event HeartBeatEventHandler HeartBeat;
// TODO - Add the OnHeartBeat method to fire the event.
...
```