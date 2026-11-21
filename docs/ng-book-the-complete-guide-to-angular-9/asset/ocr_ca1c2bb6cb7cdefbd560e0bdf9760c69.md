![](bbox=[0.305, 0.122, 0.695, 0.445])

The current list of messages is for the Reverse Bot

Implementing this is a little bit more complicated than it may seem at the surface. Say we implemented it like this:

```
var theCurrentThread: Thread;

this.currentThread.subscribe((thread: Thread) => {
    theCurrentThread = thread;
})

this.currentThreadMessages.map(
    (messages: Message[]) => {
        return _filter(messages,
            (message: Message) => {
                return message.thread.id === theCurrentThread.id;
            }
        )
    }
)
```

What's wrong with this approach? Well, if the currentThread changes, currentThreadMessages won't know about it and so we'll have an outdated list of currentThreadMessages!

What if we reversed it, and stored the current list of messages in a variable and subscribed to the changing of currentThread? We'd have the same problem only