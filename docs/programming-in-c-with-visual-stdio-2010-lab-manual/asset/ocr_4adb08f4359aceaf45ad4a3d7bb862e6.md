# Task 2: Define a new EventArgs class to support heartbeat events

+   1. In the MeasuringDevice project, add a new code file named HeartBeatEvent.cs:

+   a. In Solution Explorer, right-click the MeasuringDevice project, point to Add, and then click New Item.

+   b. In the Add New Item - MeasuringDevice dialog box, in the template list click Code File.

+   c. In the Name box, type HeartBeatEvent and then click Add.

+   2. In the code file, add a using directive to bring the System namespace into scope.

Your code should resemble the following code example.

```
using System;
```

+   3. Define a new class named HeartBeatEventArgs in the MeasuringDevice namespace. The class should extend the EventArgs class.

> Note: A custom event arguments class can contain any number of properties; these properties store information when the event is raised, enabling an event handler to receive event-specific information when the event is handled.

Your code should resemble the following code example.

```
...
namespace MeasuringDevice
{
    public class HeartBeatEventArgs : EventArgs
    {
    }
}
```

+   4. In the HeartBeatEventArgs class, add a read-only automatic DateTime property named TimeStamp.

Your code should resemble the following code example.