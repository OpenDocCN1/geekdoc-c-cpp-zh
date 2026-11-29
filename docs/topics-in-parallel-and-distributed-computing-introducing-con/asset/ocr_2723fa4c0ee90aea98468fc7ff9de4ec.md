programmers may not be accustomed to considering such things, and so this is a good opportunity to explore this important introductory programming concept arising in the medium of parallelism.

# Sample key ideas

+   - If it does not matter what order the processes run in, then code like in this example can run very efficiently.
+   - This is a good example of a situation where you need to choose carefully between looping by index and looping by element. Looping by index is ideal here.

# 3.7 COMMUNICATION

This section provides several examples of interprocess communication. As in the other sections of this chapter, the purpose is not to exhaustively cover every possibility, but rather to allow students to gain some basic exposure. While the multiprocessing module does support some shared memory mechanisms, message passing is the primary means of communication for the module, and so that is the paradigm we recommend exploring in the limited time of an introductory course.

# 3.7.1 COMMUNICATING VIA A QUEUE

The authors find it helpful to start immediately with a simple example. Figure 3.10 demonstrates the use of a queue for communication between processes. Note that the parent process creates the queue and passes it as an argument to the child process. So the child process is in fact using the same queue as the parent. In this case, the child will only receive ( get ) while the parent will only send ( put ). The child’s get is a blocking command. This means that the child process will go to sleep until it has

```
def greet(q):
    print ("child process) Waiting for name...")
    name = q.get()
    print ("child process) Well, hi", name

def sendName():
    q = Queue()

    p1 = Process(target=greet, args=(q,))
    p1.start()

    time.sleep(5) # wait for 5 seconds
    print ("main process) Ok, I'll send the name"
    q.put( "Jimmy")
```

# FIGURE 3.10

The use of a queue for communication between processes.