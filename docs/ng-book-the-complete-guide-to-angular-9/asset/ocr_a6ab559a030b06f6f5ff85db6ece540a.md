![](bbox=[0.305, 0.135, 0.695, 0.385])

# List of Threads with Chat Preview

In order to do that, we'll store the most recent Message for each Thread. We know which Message is newest by comparing the sentAt times:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

34  // Cache the most recent message for each thread
35  const messagesThread: Thread = threads[message.thread.id];
36  if (!messagesThread.lastMessage ||
37      messagesThread.lastMessage.sentAt < message.sentAt() {
38    messagesThread.lastMessage = message;
39  }
40  });
41  return threads;
42 });
```

Putting it all together, threads looks like this: