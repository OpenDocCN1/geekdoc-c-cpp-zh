

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_373_0.png)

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

What if we reversed it, and stored the current list of messages in a variable and subscribed to the changing of currentThread? We'd have the same problem only this time we would know when the thread changes but not when a new message came in.

How can we solve this problem?

It turns out, RxJS has a set of operators that we can use to **combine multiple streams**. In this case we want to say “if either `currentThread` or `messagesService.messages` changes, then we want to emit something.” For this we use the `combineLatest` operator.

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

51  this.currentThreadMessages = this.currentThread
52    .combineLatest(messagesService.messages,
53      (currentThread: Thread, messages: Message[]) => {
```

When we’re combining two streams one or the other will arrive first and there’s no guarantee what we’ll have a value on both streams, so we need to check to make sure we have what we need otherwise we’ll just return an empty list.

Now that we have both the current thread and messages, we can filter out just the messages we’re interested in:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

51  this.currentThreadMessages = this.currentThread
52    .combineLatest(messagesService.messages,
53      (currentThread: Thread, messages: Message[]) => {
54        if (currentThread && messages.length > 0) {
55          return _.chain(messages)
56            .filter((message: Message) =>
57              (message.threadId === currentThread.id))
```

One other detail, since we’re already looking at the messages for the current thread, this is a convenient area to mark these messages as read.

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

55   return _chain(messages)
56     .filter((message: Message) =>
57       (message.thread.id === currentThread.id))
58     .map((message: Message) => {
59       message.isRead = true;
60       return message;
61     })
62     .value();
```

Whether or not we should be marking messages as read here is debatable. The biggest drawback is that we're mutating objects in what is, essentially, a "read" thread. i.e. this is a read operation with a side effect, which is generally a Bad Idea. That said, in this application the currentThreadMessages only applies to the currentThread and the currentThread should always have its messages marked as read. That said, the "read with side-effects" is not a pattern I recommend in general.

Putting it together, here's what currentThreadMessages looks like:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

51   this.currentThreadMessages = this.currentThread
52     .combineLatest(messagesService.messages,
53       (currentThread: Message, messages: Message[]) => {
54     if (currentThread && messages.length > 0) {
55       return _chain(messages)
56         .filter((message: Message) =>
57           (message.thread.id === currentThread.id))
58         .map((message: Message) => {
59           message.isRead = true;
60           return message;
61         })
62         .value();
63     } else {
64       return [];
65     }
66   });
```

## Our Completed ThreadsService

Here's what our ThreadsService looks like:

## code/rxjs/rxjs-chat/src/app/thread/threads.service.ts

```
import { Injectable } from '@angular/core';
import { Subject, BehaviorSubject, Observable } from 'rxjs/Rx';
import { Thread } from './thread.model';
import { Message } from './message/message.model';
import { MessagesService } from './messages/messages.service';
import * as _ from 'lodash';

@Injectable()
export class ThreadsService {

  // 'threads' is an observable that contains the most up to date list of threads
  threads: Observable<{ [key: string]: Thread }>;

  // 'orderedThreads' contains a newest-first chronological list of threads
  orderedThreads: Observable<Thread[]>;

  // 'currentThread' contains the currently selected thread
  currentThread: Subject<Thread> =
    new BehaviorSubject<Thread>(new Thread());

  // 'currentThreadMessages' contains the set of messages for the currently
  // selected thread
  currentThreadMessages: Observable<Message[]>;

  constructor(public messagesService: MessagesService) {

    this.threads = messagesService.messages
      .map((messages: Message[]) => {
        const threads: { [key: string]: Thread } = {};
        // Store the message's thread in our accumulator 'threads'
        messages.map((message: Message) => {
          threads[message.thread.id] = threads[message.thread.id] ||
            message.thread;
        });

        // Cache the most recent message for each thread
        const messagesThread: Thread = threads[message.thread.id];
        if (!messagesThread.lastMessage ||
          messagesThread.lastMessage.sentAt < message.sentAt) {
          messagesThread.lastMessage = message;
        }
      });
    return threads;
  });
}
```

```
this.orderedThreads = this.threads
  .map((threadGroups: { [key: string]: Thread }) => {
    const threads = Object.values(threadGroups);
    return _.sortBy(threads, (t: Thread) => t.lastMessage.sentAt).reverse();
  }));
this.currentThreadMessages = this.currentThread
  .combineLatest(messagesService.messages,
    (currentThread: Thread, messages: Message[]) => {
      if (currentThread && messages.length > 0) {
        return _.chain(messages)
          .filter((message: Message) =>
            (message.thread.id === currentThread.id))
          .map((message: Message) => {
            message.isRead = true;
            return message;
          })
          .value();
      } else {
        return [];
      }
    });
this.currentThread.subscribe(this.messagesService.markThreadAsRead);
}
setCurrentThread(newThread: Thread): void {
  this.currentThread.next(newThread);
}
}
}
export const threadsServiceInjectables: Array<any> = [
  ThreadsService
];
```

## Data Model Summary

Our data model and services are complete! Now we have everything we need now to start hooking it up to our view components! In the next chapter we'll build out our 3 major components to render and interact with these streams.

## Data Architecture with Observables - Part 2: View Components

### Building Our Views: The AppComponent Top-Level Component

Let's turn our attention to our app and implement our view components.

For the sake of clarity and space, in the following sections I'll be leaving out some import statements, CSS, and a few other similar lines of code. If you're curious about each line of those details, open up the sample code because it contains everything we need to run this app.

The first thing we're going to do is create our top-level component chat-app

As we talked about earlier, the page is broken down into three top-level components:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_379_0.png)

## Chat Top-Level Components

- ChatNavBarComponent - contains the unread messages count
- ChatThreadsComponent - shows a clickable list of threads, along with the most recent message and the conversation avatar
- ChatWindowComponent - shows the messages in the current thread with an input box to send new messages

Here's what our top-level component looks like in code:

