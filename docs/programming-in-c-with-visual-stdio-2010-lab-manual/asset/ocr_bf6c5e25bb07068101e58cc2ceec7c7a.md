# Task 4: Update the IEventEnabledMeasuringDevice interface

1. In the task list, locate the TODO - Define the new event in the interface task and then double-click this task. This task is located in the IEventEnabledMeasuringDevice interface:

+   a. If the task list is not already visible, on the View menu, click Task List.
+   b. If the Task List is displaying User Tasks, in the drop-down list box click Comments.
+   c. Double-click the TODO - Define the new event in the interface task.

2. Remove this comment and add an event called HeartBeat to the interface. The event should specify that subscribers use the HeartBeatEventHandler delegate type to specify the method to run when the event is raised. Your code should resemble the following code example.

```
...
// Event that fires every heartbeat.
event HeartBeatEventHandler HeartBeat;
...
// TODO - Define the HeartBeatInterval property in the interface.
...
```

3. Remove the TODO - Define the HeartBeatInterval property in the interface comment, and then add a read-only integer property called HeartBeatInterval to the interface. Your code should resemble the following code example.

```
...
// Read-only heartbeat interval - set in constructor.
int HeartBeatInterval { get; }
}
...
```

# Task 5: Add the HeartBeat event and HeartBeatInterval property to the MeasureDataDevice class

1. In the task list, locate the TODO - Add the HeartBeatInterval property task, and then double-click this task. This task is located in the MeasureDataDevice class.