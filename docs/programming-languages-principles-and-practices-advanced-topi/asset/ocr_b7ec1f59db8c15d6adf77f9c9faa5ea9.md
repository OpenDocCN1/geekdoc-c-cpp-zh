An important question to be addressed when defining semaphores is the method used to choose a suspended process for continued execution when a call to Signal is made. Possibilities include making a random choice, using a first in, first out strategy, or using some sort of priority system. This choice has a major effect on the behavior of concurrent programs using semaphores.

As defined, a semaphore can be thought of as an abstract data type, with some added requirements. Indeed, semaphores can be defined using a Java class definition as given in Figure 13.7.(1)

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

# 13.4.1 A Bounded Buffer Using Semaphores

We can write a version of the bounded buffer class that uses semaphores to enforce synchronization and mutual exclusion, as shown in Figure 13.8. (The rest of the program of Figure 13.6 can remain exactly the same.) We note a number of things about this solution.

The solution uses three semaphores. The first, mutEx, provides mutual exclusion to code that changes the private state of a Buffer. The semaphores nonEmpty and nonFull maintain the status of the number of stored items available. Note that all Java synchronization mechanisms—synchronized methods, calls to wait and notifyAll—are now gone from the Buffer code itself, since they are indirectly supplied by the semaphores.

(1)This simplified code ignores several Java issues, particularly those surrounding interrupts (as indicated by the throws InterruptedException declaration for delay); see Exercise 13.28.