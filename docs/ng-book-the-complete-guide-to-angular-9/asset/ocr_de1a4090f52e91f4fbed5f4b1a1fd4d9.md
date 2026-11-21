```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

58	this.create
59		.map(function(message: Message): IMessagesOperation {
60			return (messages: Message[]) => {
61				return messages.concat(message);
62			};
63		})
64		.subscribe(this.updates);
```

What we're doing here is *subscribing* the updates stream to listen to the create stream. This means that if create receives a Message it will emit an IMessagesOperation that will be received by updates and then the Message will be added to messages.

Here's a diagram that shows our current situation:

![](bbox=[0.3, 0.45, 0.9, 0.7])

Creating a new message, starting with the create stream

This is great because it means we get a few things:

+   1. The current list of messages from messages
+   2. A way to process operations on the current list of messages (via updates)
+   3. An easy-to-use stream to put create operations on our updates stream (via create)