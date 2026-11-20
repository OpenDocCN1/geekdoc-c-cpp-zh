At any point in its lifetime, an event emitter can have zero or more listeners attached to it. The listeners for each event type can be inspected in several ways.

If you are interested in only determining the number of attached listeners, then look no further than the EventEmitter.listenerCount() method.

(Note: Listeners are important because the main program should know if listeners are being added on the fly to an event, else the program will malfunction because additional listeners will get called.)

![](bbox=[0.0, 0.215, 1.0, 0.535])

# Code Explanation:-

+   1. We are defining an eventEmitter type which is required for using the event-related methods.
+   2. We are then defining an object called emitter which will be used to define our event handlers.
+   3. We are creating 2 events handlers which basically do nothing. This is kept simple for our example just to show how the listenerCount method works.
+   4. Now when you invoke the listenerCount method on our data_received event, it will send the number of event listeners attached to this event in the console log.

If the code is executed properly, the value of 2 will be shown in the console log.

# 3. The newListener Event

Each time a new event handler is registered, the event emitter emits a newListener event. This event is used to detect new event handlers. You typically use newListener event when you need to allocate resources or perform some action for each new event handler.