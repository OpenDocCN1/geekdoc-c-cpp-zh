Play around with the MessagesService and get a feel for the streams there. We're going to be using them in the next section where we build the ThreadsService.

# The ThreadsService

On our ThreadsService were going to define four streams that emit respectively:

+   1. A map of the current set of Threads (in threads)
+   2. A chronological list of Threads, newest-first (in orderedthreads)
+   3. The currently selected Thread (in currentThread)
+   4. The list of Messages for the currently selected Thread (in currentThreadMessages)

Let's walk through how to build each of these streams, and we'll learn a little more about RxJS along the way.

# A map of the current set of Threads (in threads)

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
12 threads: Observable<{ key: string: Thread }>;
```