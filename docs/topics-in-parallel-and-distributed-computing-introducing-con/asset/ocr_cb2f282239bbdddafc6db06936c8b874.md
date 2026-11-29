```
***
def greet2():
    for 5 times
        get name from queue
        say hello

def defineName2():
    queue
    make a child process, give it the queue
    start it
    for 5 times
        sleep for a bit
        put another name in the queue

...
```

FIGURE 3.11
Pseudocode for an extended exercise for communicating via a queue.

```
from random import randint

def greet2(a):
    for i in range(5):
        print
        print "(child process) Waiting for name", i
        name = q.get()
        print "(child process) Well, hi", name

def sendName2():
    q = Queue()
    pl = Process(target=greet2, args=(q,))
    pl.start()

    for i in range(5):
        time.sleep(1)
        print "(main process) Ok, I'll send the name"
        q.put("George"+str(i))
```

FIGURE 3.12
Python script for an extended exercise for communicating via a queue.

# 3.7.3 THE JOIN METHOD

In parallel programming, a join operation instructs the executing process to block until the process on which the join is called finishes. For example, if a parent process creates a child process in variable p1 and then calls p1.join(), then the parent process will block on that join call until p1 finishes. One important point to emphasize again in this example is that the parent process blocks, not the process on which join is called (p1)—hence, the careful language at the start of this paragraph: the executing process blocks until the process on which the join is called finishes.

The word "join" can sometimes be confusing for students. The example in Figure 3.13 provides a very physical analogy, of the parent process waiting (using