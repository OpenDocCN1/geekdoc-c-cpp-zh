
- We'll maintain state in messages which will hold an Array of the most current Messages
- We use an updates stream which is a **stream of functions** to apply to messages

You can think of it this way: any function that is put on the updates stream will change the list of current messages. A function that is put on the `updates` stream should accept a **list of `Messages`** and then **return a list of `Messages`**. Let's formalize this idea by creating an interface in code:

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

interface IMessagesOperation extends Function {
  (messages: Message[]): Message[];
}
```

Let's define our updates stream:

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

// 'updates' receives _operations_ to be applied to our 'messages'
// It's a way we can perform changes on *all* messages (that are currently
// stored in 'messages')
updates: Subject<any> = new Subject<any>();
```

Remember, updates receives `operations` that will be applied to our list of messages. But how do we make that connection? We do (in the constructor of our `MessagesService`) like this:

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

constructor() {
  this.messages = this.updates
    // watch the updates and accumulate operations on the messages
    .scan((messages: Message[],
      operation: IMessagesOperation) => {
      return operation(messages);
    },
    initialMessages)
  // make sure we can share the most recent list of messages across anyone
}
```

This code introduces a new stream function: scan^85. If you're familiar with functional programming, scan is a lot like reduce: it runs the function for each element in the incoming stream and accumulates a value. What's special about scan is that it will emit a value for each intermediate result. That is, it doesn't wait for the stream to complete before emitting a result, which is exactly what we want.

When we call this.updates.scan, we are creating a new stream that is subscribed to the updates stream. On each pass, we're given:

- 1. the messages we're accumulating and
- 2. the new operation to apply.

and then we return the new Message[].

## Sharing the Stream

One thing to know about streams is that they aren't shareable by default. That is, if one subscriber reads a value from a stream, it can be gone forever. In the case of our messages, we want to 1. share the same stream among many subscribers and 2. replay the last value for any subscribers who come "late".

- publishReplay lets us share a subscription between multiple subscribers and replay n number of values to future subscribers. (see publish^86 and replay^87)
- refCount^86 - makes it easier to use the return value of publish, by managing when the observable will emit values

- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/scan.md
- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/publish.md
- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/replay.md
- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/refcount.md

## Wait, so what does refCount do?

refCount can be a little tricky to understand because it relates to how one manages “hot” and “cold” observables. We’re not going to dive deep into explaining how this works and we direct the reader to:

- RxJS docs on refCount^99
- Introduction to Rx: Hot and Cold observables^90
- RefCount Marble Diagram^91

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

32 // watch the updates and accumulate operations on the messages
33 .scan((messages: Message[],
34     operation: (IMessagesOperation) => {
35         return operation(messages);
36     },
37     initialMessages)
38
39 // make sure we can share the most recent list of messages across anyone
40 // who’s interested in subscribing and cache the last known list of
41 // messages
42 .publishReplay(1)
.refCount();
```

## Adding Messages to the messages Stream

Now we could add a Message to the messages stream like so:

```
var myMessage = new Message(/** params here... */);

updates.next((messages: Message[]) => {
    return messages.concat(myMessage);
})
```

- https://github.com/Reactive-Extensions/RxJS/blob/master/doc/api/core/operators/refcount.md
- http://www.introtx.com/Content/v1.0.10621.14/HotAndColdObservables.html#RefCount
- http://reactivex.io/documentation/operators/refcount.html

Above, we’re adding an operation to the updates stream. The effect is that messages is “subscribed” to that stream and so it will apply that operation which will concat our newMessage on to the accumulated list of messages.

> It’s okay if this takes a few minutes to mull over. It can feel a little foreign if you’re not used to this style of programming.

One problem with the above approach is that it’s a bit verbose to use. It would be nice to not have to write that inner function every time. We could do something like this:

```
addMessage(newMessage: Message) {
  updates.next((messages: Message[]): Message[] => {
    return messages.concat(newMessage);
  })
}
```

```
// somewhere else
```

```
var myMessage = new Message(/* params here... */);
MessagesService.addMessage(myMessage);
```

This is a little bit better, but it’s not “the reactive way”. In part, because this action of creating a message isn’t composable with other streams. (Also this method is circumventing our newMessages stream. More on that later.)

A reactive way of creating a new message would be to have a stream that accepts Messages to add to the list. Again, this can be a bit new if you’re not used to thinking this way. Here’s how you’d implement it:

First we make an “action stream” called create. (The term “action stream” is only meant to describe its role in our service. The stream itself is still a regular Subject):

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

// action streams
create: Subject<Message> = new Subject<Message>();
```

Next, in our constructor we configure the create stream:

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts

this.create
  .map(function(message: Message): IMessagesOperation {
    return (messages: Message[]) => {
      return messages.concat(message);
    };
  });
```

The map operator is a lot like the built-in Array.map function in JavaScript except that it works on streams. That is, it runs the function once for each item in the stream and emits the return value of the function.

In this case, we're saying “for each Message we receive as input, return an IMessageOperation that adds this message to the list”. Put another way, this stream will emit a **function** which accepts the list of Messages and adds this Message to our list of messages.

Now that we have the create stream, we still have one thing left to do: we need to actually hook it up to the updates stream. We do that by using subscribe.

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

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_357_0.png)

Creating a new message, starting with the create stream

This is great because it means we get a few things:

- 1. The current list of messages from messages
- 2. A way to process operations on the current list of messages (via updates)
- 3. An easy-to-use stream to put create operations on our updates stream (via create)
