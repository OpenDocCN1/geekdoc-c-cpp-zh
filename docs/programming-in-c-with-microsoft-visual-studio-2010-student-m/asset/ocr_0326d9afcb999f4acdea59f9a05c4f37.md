called. The property should have a **private set** accessor method to enable the constructor to set the property.

+   4. Remove the **TODO** - Add the **HeartBeat** event comment, and add the **HeartBeat** event that the **IEventEnabledMeasuringDevice** interface defines.

+   5. Remove the **TODO** - add the **OnHeartBeat** method to fire the event comment, and add a protected virtual void method named **OnHeartBeat** that takes no parameters.

+   6. In the **OnHeartBeat** method, add code to perform the following actions:

+   a. Check whether the **HeartBeat** event has any subscribers.

+   b. If the event has subscribers, raise the event, passing the current object and a new instance of the **HeartBeatEventArgs** object as parameters.

# Task 6: Use a BackgroundWorker object to generate the heartbeat

+   1. Remove the **TODO** - Declare the **BackgroundWorker** to generate the heartbeat comment, and then define a private **BackgroundWorker** object named **heartBeatTimer**.

+   2. Remove the **TODO** - Create a method to configure the **BackgroundWorker** using **Lambda Expressions** comment, and declare a private method named **StartHeartBeat** that accepts no parameters and does not return a value.

+   3. In the **StartHeartBeat** method, add code to perform the following actions:

+   a. Instantiate the **heartBeatTimer** **BackgroundWorker** object.

+   b. Configure the **heartBeatTimer** object to support cancellation.

+   c. Configure the **heartBeatTimer** object to support progress notification.

+   4. Add a handler for the **heartBeatTimer DoWork** event by using a lambda expression to define the actions to be performed. The lambda expression should take two parameters (use the names o and args). In the lambda expression body, add a **while** loop that continually iterates and contains code to perform the following actions:

+   a. Use the static **Thread.Sleep** method to put the current thread to sleep for the length of time that the **HeartBeatInterval** property indicates.

+   b. Check the value of the **disposed** property. If the value is **true**, terminate the loop.