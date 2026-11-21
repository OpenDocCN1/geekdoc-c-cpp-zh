```
public class MainThread (
    public static void main(String[] args) {
        long id = Thread.currentThread().getId();
        String name = Thread.currentThread().getName();
        ...
    }
)
```

# ## 1.7 What properties does each Java thread have?

Each Java thread has the following properties:

+   - an identifier of type long that is unique within the JVM
+   - a name of type String
+   - a priority of type int
+   - a state of type `java.lang.Thread.State`
+   - a thread group the thread belongs to

# ## 1.8 What is the purpose of thread groups?

Each thread belongs to a group of threads. The JDK class `java.lang.ThreadGroup` provides some methods to handle a whole group of Threads. With these methods we can, for example, interrupt all threads of a group or set their maximum priority.

# ## 1.9 What states can a thread have and what is the meaning of each state?

+   - **NEW**: A thread that has not yet started is in this state.
+   - **RUNNABLE**: A thread executing in the Java virtual machine is in this state.
+   - **BLOCKED**: A thread that is blocked waiting for a monitor lock is in this state.
+   - **WAITING**: A thread that is waiting indefinitely for another thread to perform a particular action is in this state.
+   - **TIMED_WAITING**: A thread that is waiting for another thread to perform an action for up to a specified waiting time is in this state.
+   - **TERMINATED**: A thread that has exited is in this state.

# ## 1.10 How do we set the priority of a thread?

The priority of a thread is set by using the method `setPriority(int)`. To set the priority to the maximum value, we use the constant `Thread.MAX_PRIORITY` and to set it to the minimum value we use the constant `Thread.MIN_PRIORITY` because these values can differ between different JVM implementations.