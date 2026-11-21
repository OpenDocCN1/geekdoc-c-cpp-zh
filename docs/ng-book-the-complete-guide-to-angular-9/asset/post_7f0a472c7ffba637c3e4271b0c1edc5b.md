
Anywhere in our code, if we want to get the most current list of messages, we just have to go to the messages stream. But we have a problem, **we still haven't connected this flow to the newMessages stream.**

It would be great if we had a way to easily connect this stream with any Message that comes from newMessages. It turns out, it's really easy:

```
code/rxjs/rxjs-chat/src/app/message/messages.service.ts
this.newMessages
.subscribe(this.create);
```

Now our diagram looks like this:

![](img/1204825bdf4f4cc0b8d4ecb54d2646ee_358_0.png)

Creating a new message, starting with the newMessages stream

Now our flow is complete! It's the best of both worlds: we're able to subscribe to the stream of individual messages through newMessages, but if we just want the most up-to-date list, we can subscribe to messages.

It's worth pointing out some implications of this design: if you subscribe to newMessages directly, you have to be careful about changes that may happen downstream. Here are three things to consider: First, you obviously won't get any downstream updates that are applied to the Messages. Second, in this case, we have mutable Message objects. So if you subscribe to newMessages and store a reference to a Message, that Message's attributes may change. Third, in the case where you want to take advantage of the mutability of our Messages you may not be able to. Consider the case where we could put an operation on the updates queue that makes a copy of each Message and then mutates the copy. (This is probably a better design than what we're doing here.) In this case, you couldn't rely on any Message emitted directly from newMessages being in its "final" state. That said, as long as you keep these considerations in mind, you shouldn't have too much trouble.

## Our completed MessagesService

Here's what the completed MessagesService looks like:

```
code/rxjs/rxjs-chat/src/app/messages/messages.service.ts
import { Injectable } from '@angular/core';
import { Subject, Observable } from 'rxjs';
import { User } from './../user/user.model';
import { Thread } from './../thread/thread.model';
import { Message } from './../message/message.model';

const initialMessages: Message[] = [];

interface IMessagesOperation extends Function {
  (messages: Message[]): Message[];
}

@Injectable()
export class MessagesService {
  // a stream that publishes new messages only once
16 newMessages: Subject<Message> = new Subject<Message>();
17
18 // 'messages' is a stream that emits an array of the most up to date messages
19 messages: Observable<Message[]>;
20
21 // 'updates' receives operations to be applied to our 'messages'
22 // it's a way we can perform changes on *all* messages (that are currently
23 // stored in 'messages')
24 updates: Subject<any> = new Subject<any>();
25
26 // action streams
27 create: Subject<Message> = new Subject<Message>();
28 markThreadAsRead: Subject<any> = new Subject<any>();
29
30 constructor() {
31 this.messages = this.updates
32 // watch the updates and accumulate operations on the messages
33 .scan((messages: Message[],
34 operation: IMessagesOperation) => {
35 return operation(messages);
36 },
37 initialMessages)
38
39 // make sure we can share the most recent list of messages across anyone
40 // who's interested in subscribing and cache the last known list of
41 // messages
42 .publishReplay(1)
43 .refCount();
44
45 // 'create' takes a Message and then puts an operation (the inner function)
46 // on the 'updates' stream to add the Message to the list of messages.
47 //
48 // That is, for each item that gets added to 'create' (by using 'next')
49 // this stream emits a concat operation function.
50 //
51 // Next we subscribe 'this.updates' to listen to this stream, which means
52 // that it will receive each operation that is created
53 //
54 // Note that it would be perfectly acceptable to simply modify the
55 // "addMessage" function below to simply add the inner operation function to
56 // the update stream directly and get rid of this extra action stream
57 // entirely. The pros are that it is potentially clearer. The cons are that
58 // the stream is no longer composable.
59 this.create
60 .map(function(message: Message): IMessagesOperation {
return (messages: Message[]) => {
  return messages.concat(message);
};
}).
.subscribe(this.updates);

this.newMessages
  .subscribe(this.create);

// similarly, 'markThreadAsRead' takes a Thread and then puts an operation
// on the 'updates' stream to mark the Messages as read
this.markThreadAsRead
  .map((thread: Thread) => {
    return (messages: Message[]) => {
      return messages.map((message: Message) => {
        // note that we're manipulating 'message' directly here. Mutability
        // can be confusing and there are lots of reasons why you might want
        // to, say, copy the Message object or some other 'immutable' here
        if (message.threadId === thread.id) {
          message.isRead = true;
        }
        return message;
      });
    };
  })
  .subscribe(this.updates);
}

// an imperative function call to this action stream
addMessage(message: Message): void {
  this.newMessages.next(message);
}

messagesForThreadUser(thread: Thread, user: User): Observable<Message> {
  return this.newMessages
    .filter((message: Message) => {
      // belongs to this thread
      return message.threadId === thread.id &&
        // and isn't authored by this user
        (message.author.id !== user.id);
    });
}
}
}
export const messagesServiceInjectables: Array<any> = [
MessagesService
];
```

## Trying out MessagesService

If you haven't already, this would be a good time to open up the code and play around with the MessagesService to get a feel for how it works. We've got an example you can start with in code/rxjs/rxjs-chat/src/app/message/messages.service.spec.ts.

> To run the tests in this project, open up your terminal then:
>
> cd /path/to/code/rxjs/rxjs-chat / <-- your path will vary
> npm install
> npm run test

Let's start by creating a few instances of our models to use:

```
import { MessagesService } from './messages.service';
import { Message } from './message.model';
import { Thread } from './../thread/thread.model';
import { User } from './../user/user.model';
describe('MessagesService', () => {
  it('should test', () => {
    const user: User = new User('Nate', '');
    const thread: Thread = new Thread('t1', 'Nate', '');
    const m1: Message = new Message({
      author: user,
      text: 'Hi!',
      thread: thread
    });
    const m2: Message = new Message({
      author: user,
      text: 'Bye!',
      thread: thread
    });
  });
});
```

## Next let's subscribe to a couple of our streams:

```
code/rxjs/rxjs-chat/src/app/message/messages.service.spec.ts
```

```
const messagesService: MessagesService = new MessagesService();
// listen to each message individually as it comes in
messagesService.newMessages
 .subscribe((message: Message) => {
 console.log('=> newMessages: ' + message.text);
});
// listen to the stream of most current messages
messagesService.messages
 .subscribe((messages: Message[]) => {
 console.log('=> messages: ' + messages.length);
});
messagesService.addMessage(m1);
messagesService.addMessage(m2);
// => messages: 1
// => newMessages: Hi!
// => messages: 2
// => newMessages: Bye!
});
});
```

Notice that even though we subscribed to newMessages first and newMessages is called directly by addMessage, our messages subscription is logged first. The reason for this is because messages subscribed to newMessages earlier than our subscription in this test (when MessagesService was instantiated). You shouldn't be relying on the ordering of independent streams in your code, but why it works this way is worth thinking about.

Play around with the MessagesService and get a feel for the streams there. We're going to be using them in the next section where we build the ThreadsService.

## The ThreadsService

On our ThreadsService, we're going to define four streams that emit respectively:

- 1. A map of the current set of Threads (in threads)
- 2. A chronological list of Threads, newest-first (in orderedThreads)
- 3. The currently selected Thread (in currentThread)
- 4. The list of Messages for the currently selected Thread (in currentThreadMessages)

Let's walk through how to build each of these streams, and we'll learn a little more about RxJS along the way.

## A map of the current set of Threads (in threads)

Let's start by defining our ThreadsService class and the instance variable that will emit the Threads:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.ts
1 import { Injectable } from '@angular/core';
2 import { Subject, BehaviorSubject, Observable } from 'rxjs/Rx';
3 import { Thread } from './thread.model';
4 import { Message } from '../message/message.model';
5 import { MessagesService } from '../message/messages.service';
6 import * as _ from 'lodash';
7
8 @Injectable()
9 export class ThreadsService {
10

11 // 'threads' is an observable that contains the most up to date list of threads
12 threads: Observable<{ [key: string]: Thread }>;
```
