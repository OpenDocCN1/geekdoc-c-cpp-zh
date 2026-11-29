```
def slowpoke(lock):
    lock.acquire()
    print "I require ()"
    print "Slowpoke: Ok, I'm coming"
    lock.release()

def haveToWait():
    lock = Lock()
    p1 = Process(target=slowpoke, args=(lock,))
    p1.start()
    print "Waiter: Any day now..."
    p1.join()
    print "Waiter: Finally! Geez."
```

FIGURE 3.13 Using join() for coordination between processes.

join() for a “slowpoke” child process to catch up. The child process is slow because of the sleep(10) call. Note also the use of a lock to manage the shared stdout.
It should be pointed out, however, that join is not always necessary for process coordination. Often a similar result can be obtained by blocking on a queue get, as described in Sections 3.7.4 and 3.7.5.

+   Sample key ideas
+   * p.join() makes the currently running process wait for p to finish. Be careful! It is not the other way around.
+   * join will slow things down (since it makes a process wait), but it can be used to enforce a particular order of activity.
+   * Anonymous processes cannot be used with join, because you have to both start it and join with it, which means you will need a variable to be able to refer to the process.

# 3.7.4 OBTAINING A RESULT FROM A SINGLE CHILD

While earlier sections demonstrated a parent process sending data to a child via a queue, this exercise allows students to practice the other way around: a child that performs a computation which is then obtained by the parent. Consider two functions: addTwoNumbers, and addTwoPar. addTwoNumbers takes two numbers as arguments, adds them, and places the result in a queue (which was also passed as an argument), addTwoPar asks the user to enter two numbers, passes them and a queue to addTwoNumbers in a new process, waits for the result, and then prints it.

The starting code provided to the students is shown in Figure 3.14. The completed exercise is shown in Figure 3.15. We choose to use starter code here because, as an in-class exercise with limited time available, it is important to get to the key points addressed by the example. Thus, the starter code enables students to bypass side issues. Of course, given more time, these “side issues” could provide a good review,