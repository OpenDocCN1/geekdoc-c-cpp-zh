
An important question to be addressed when defining semaphores is the method used to choose a suspended process for continued execution when a call to Signal is made. Possibilities include making a random choice, using a first in, first out strategy, or using some sort of priority system. This choice has a major effect on the behavior of concurrent programs using semaphores.

As defined, a semaphore can be thought of as an abstract data type, with some added requirements. Indeed, semaphores can be defined using a Java class definition as given in Figure 13.7 (1).

```
class Semaphore{
    private int count;
    public Semaphore(int initialCount){
        count = initialCount;
    }
    public synchronized void delay() throws InterruptedException{
        while (count <= 0) wait();
        count--;
    }
    public synchronized void signal(){
        count++;
        notify();
    }
}
```

Figure 13.7 Simplified Java code for a semaphore

This code uses a call to notify rather than notifyAll, because each semaphore's wait-list is waiting on a single condition—that count should be greater than 0—so that only one waiting thread needs to be awakened at a time.

### 13.4.1 A Bounded Buffer Using Semaphores

We can write a version of the bounded buffer class that uses semaphores to enforce synchronization and mutual exclusion, as shown in Figure 13.8. (The rest of the program of Figure 13.6 can remain exactly the same.) We note a number of things about this solution.

The solution uses three semaphores. The first, mutEx, provides mutual exclusion to code that changes the private state of a Buffer. The semaphores nonEmpty and nonFull maintain the status of the number of stored items available. Note that all Java synchronization mechanisms—synchronized methods, calls to wait and notifyAll—are now gone from the Buffer code itself, since they are indirectly supplied by the semaphores.

(1) This simplified code ignores several Java issues, particularly those surrounding interrupts (as indicated by the throws InterruptedException declaration for delay); see Exercise 13.28.

```
class Buffer{
    private final char[] buf;
    private int start = -1;
    private int end = -1;
    private int size = 0;
    private Semaphore nonFull, nonEmpty, mutEx;

    public Buffer(int length) {
        buf = new char[length];
        nonFull = new Semaphore(length);
        nonEmpty = new Semaphore(0);
        mutEx = new Semaphore(1);
    }

    public boolean more() {
        return size > 0;
    }

    public void put(char ch) {
        try {
            nonFull.delay();
            mutEx.delay();
            end = (end+1) % buf.length;
            buf[end] = ch;
            size++;
            mutEx.signal();
            nonEmpty.signal();
        } catch (InterruptedException e)
            { Thread.currentThread().interrupt(); }
    }

    public char get() {
        try {
            nonEmpty.delay();
            mutEx.delay();
            start = (start+1) % buf.length;
            char ch = buf[start];
            size--;
            mutEx.signal();
            nonFull.signal();
            return ch;
        } catch (InterruptedException e)
            { Thread.currentThread().interrupt(); }
            return 0;
    }
}
```

### 13.4.2 Difficulties with Semaphores

The basic difficulty with semaphores is that, even though the semaphores themselves are protected, there is no protection from their incorrect use or misuse by programmers. For example, if a programmer incorrectly writes:

```
Signal(S);
...
Delay(S);
```

then the surrounded code is not a critical region and can be entered at will by any process. On the other hand, if a programmer writes:

```
Delay(S);
...
Delay(S);
```

then it is likely that the process will block at the second Delay, never to resume execution. It is also possible for the use of semaphores to cause deadlock. A typical example is represented by the following code in two processes, with two semaphores S1 and S2:

```
Process 1: Delay(S1);
           Delay(S2);
           ...
           Signal(S1);
           Signal(S1);
Process 2: Delay(S1);
           Delay(S2);
           ...
           Signal(S1);
           Signal(S2);
```

If Process 1 executes Delay(S1) at the same time that Process 2 executes Delay(S2), then each will block waiting for the other to issue a Signal. Deadlock has occurred.

To remove some of the insecurities in the use of semaphores, the monitor was invented; see Section 13.5.

### 13.4.3 Implementation of Semaphores

Generally, semaphores are implemented with some form of hardware support. Even on single-processor systems this is not an entirely trivial proposition, since an operating system may possibly interrupt a process between any two machine instructions. One common method for implementing semaphores on a single-processor system is the TestAndSet machine instruction, which is a single machine instruction that tests a memory location and simultaneously increments or decrements the location if the test succeeds.

Assuming that such a TestAndSet operation returns the value of its location parameter and decrements its location parameter if it is > 0, we can implement Signal and Delay with the following code schemas:

```
Delay(S): while TestAndSet(S) <= 0 do {nothing};
Signal(S) : S = S + 1;
```

This implementation causes a blocked process to busy-wait or spin in a while-loop until S becomes positive again through a call to Signal by another process. (Semaphores implemented this way are sometimes called spin-locks.) It also leaves unresolved the order in which waiting processes are reactivated: It may be random or in some order imposed by the operating system. In the worst case, a waiting process may be preempted by many incoming calls to Delay from new processes and never get to execute despite a sufficient number of calls to Signal. Such a situation is called starvation. Starvation is prevented by the use of a scheduling system that is fair—that is, guarantees that every process will execute within a finite period of time. In general, avoiding starvation is a much more difficult problem to solve than avoidance of deadlock (which itself is not trivial). For example, neither Java nor Ada automatically provide for fair scheduling, although it is possible to achieve it with some effort. (See the Notes and References.)

Modern shared-memory systems often provide facilities for semaphores that do not require busy-waiting. Semaphores are special memory locations that can be accessed by only one processor at a time, and a queue is provided for each semaphore to store the processes that are waiting for it.

## 13.5 Monitors

A monitor is a language construct that attempts to encapsulate the mutual exclusion and synchronization mechanisms of semaphores. The idea is that a more structured construct will reduce programming errors and improve the readability and correctness of code. Originally designed by Per Brinch-Hansen and C. A. R. Hoare in the early 1970s, it has been used in the languages Concurrent Pascal and Mesa. It is also the basis for the concurrency mechanisms of both Java and Ada95, as you will see shortly.

A monitor is an abstract data type mechanism with the added property of mutual exclusion. It encapsulates shared data and operations on these data. At most one process at a time can be “inside” the monitor—using any of the monitor’s operations. To keep track of processes waiting to use its operations, a monitor has an associated wait queue, which is organized in some fair fashion (so that processes do not wait in the queue forever as other processes arrive)—for example, as a regular first in, first out queue.

A monitor, therefore, can be viewed as a language entity with the schematic structure shown in Figure 13.9.

| shared variable declarations | entry queue for processes |
| operation declarations | |
| initialization code | |

Figure 13.9 The structure of a monitor
