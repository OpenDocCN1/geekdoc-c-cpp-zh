# # Events in Node.js

Events are one of the key concepts in Node.js and sometimes Node.js is referred to as an Event-driven framework.

Basically, an event is something that happens. For example, if a connection is established to a database, then the database connection event is triggered. Event driven programming is to create functions that will be triggered when specific events are triggered.

Let's look at a basic example of defining an event in Node.js.

We are going to create an event called 'data_received'. When this event is triggered, the text "data received" will be sent to the console.

```
var events = require('events');
var eventEmitter = new events.EventEmitter();
eventEmitter.on('data_received', function() {
console.log('data received succesfully.');
});
eventEmitter.emit('data_received');
```

# ## Code Explanation:-

+   1. Use the require function to include the 'events' module. With this module, you will be able to create events in Node.js.
+   
+   2. Create a new events emitter. This is used to bind the event, which in our case is "data_received" to a callback function which is defined in step3.
+   
+   3. We define an event-driven function which says that if in case the "data_received" event is triggered then we should output the text "data_received" to the console.
+   
+   4. Finally, we do have a manual trigger of our event using the eventEmitter.emit function. This will trigger the data_received event.

When the program is run, the text "data received" will be sent to the console as shown below.