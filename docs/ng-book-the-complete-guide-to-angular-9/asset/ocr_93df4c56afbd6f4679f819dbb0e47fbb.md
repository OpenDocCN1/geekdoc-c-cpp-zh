```
const m1: Message = new Message({
  author: 'nate',
  text: 'HI!',
  thread: t1
});

const m2: Message = new Message({
  author: 'felipe',
  text: 'where did you get that hat?',
  thread: t1
});

const m3: Message = new Message({
  author: 'nate',
  text: 'Did you bring the briefcase?',
  thread: t2
});
```

Now let's create an instance of our services:

```
code/rxjs/rxjs-chat/src/app/thread/threads.service.spec.ts
```

```
const messagesService: MessagesService = new MessagesService();
const threadsService: ThreadsService = new ThreadsService(messagesService);
```

> Notice here that we're passing messagesService as an argument to the constructor of our ThreadsService. Normally we let the Dependency Injection system handle this for us. But in our test, we can provide the dependencies ourselves.

Let's subscribe to threads and log out what comes through: