```
// TODO - Create a method to configure the background Worker by using
// Lambda Expressions.
...
```

+   2. Remove the TODO - Create a method to configure the BackgroundWorker using Lambda Expressions comment, and declare a private method named StartHeartBeat that accepts no parameters and does not return a value.
+   Your code should resemble the following code example.

```
...
// Start the BackgroundWorker that fires the heartbeat.
private void StartHeartBeat()
{
}
...
```

+   3. In the StartHeartBeat method, add code to perform the following actions:
+   a. Instantiate the heartBeatTimer BackgroundWorker object.
+   b. Configure the heartBeatTimer object to support cancellation.
+   c. Configure the heartBeatTimer object to support progress notification.
+   Your code should resemble the following code example.

```
...
private void StartHeartBeat()
{
    heartBeatTimer = new BackgroundWorker();
    heartBeatTimer.WorkerSupportsCancellation = true;
    heartBeatTimer.WorkerReportsProgress = true;
}
...
```

+   4. Add a handler for the heartBeatTimer DoWork event by using a lambda expression to define the actions to be performed. The lambda expression should take two parameters (use the names o and arg). In the lambda expression body, add a while loop that continually iterates and contains code to perform the following actions:
+   a. Use the static Thread.Sleep method to put the current thread to sleep for the length of time that the HeartBeatInterval property indicates.