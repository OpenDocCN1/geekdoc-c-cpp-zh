```
code/rxjs/rxjs-chat/src/app/thread/threads.service.spec.ts
37 const threadsService: ThreadsService = new ThreadsService(messagesService);
38
39 threadsService.threads
40 .subscribe((threadIdx: { [key: string]: Thread }) => {
41 const threads: Thread[] = values(threadIdx);
42 const threadNames: string = _.map(threads, (t: Thread) => t.name)
43 .join(', ');
44 console.log('=> threads (${threads.length}): ${threadNames} ');
45 });
46
47 messagesService.addMessage(m1);
48 messagesService.addMessage(m2);
49 messagesService.addMessage(m3);
50
51 // => threads (1): Thread 1
52 // => threads (1): Thread 1
53 // => threads (2): Thread 1, Thread 2
54
55 });
56 });
```

# A chronological list of Threads, newest-first (in orderedthreads)

threads gives us a map which acts as an “index” of our list of threads. But we want the threads view to be ordered according to the most recent message.