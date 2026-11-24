5. Add a constructor to the **HeartBeatEventArgs** class. The constructor should accept no arguments, and initialize the **TimeStamp** property to the date and time when the class is constructed. The constructor should also extend the base class constructor.

# Task 3: Declare a new delegate type

Below the **HeartBeatEventArgs** class, declare a `public delegate` type named **HeartBeatEventHandler**. The delegate should refer to a method that does not return a value, but that has the following parameters:

+   a. An **object** parameter named `sender`.

+   b. A **HeartBeatEventArgs** parameter named `args`.

# Task 4: Update the IEventEnabledMeasuringDevice interface

+   1. In the task list, locate the **TODO - Define the new event in the interface** task and then double-click this task. This task is located in the **IEventEnabledMeasuringDevice** interface

+   2. Remove this comment and add an event called **HeartBeat** to the interface. The event should specify that subscribers use the **HeartBeatEventHandler** delegate type to specify the method to run when the event is raised.

+   3. Remove the **TODO - Define the HeartBeatInterval member in the interface** comment, and then add a read-only integer property called **HeartBeatInterval** to the interface.

# Task 5: Add the HeartBeat event and HeartBeatInterval property to the MeasureDataDevice class

+   1. In the task list, locate the **TODO - Add the HeartBeatInterval property** task, and then double-click this task. This task is located in the **MeasureDataDevice** class.

+   2. Remove the **TODO - Add the HeartBeatInterval property** comment, and add a protected integer member named **heartBeatIntervalTime**.

+   3. Add code to implement the public integer property **HeartBeatInterval** that the **IEventEnabledMeasuringDevice** interface defines. The property should return the value of the **heartBeatInterval** member when the **get** accessor method is