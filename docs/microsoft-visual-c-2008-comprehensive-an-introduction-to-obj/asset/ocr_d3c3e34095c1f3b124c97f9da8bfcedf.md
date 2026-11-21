If a thread cannot finish until another thread does, the one that can't continue can call the other thread's Join() method. The two threads are then joined, meaning that the thread that couldn't continue leaves the WaitSleepJoin state and enters the Running state when the other thread finishes.

# THE SUSPENDED STATE

When a running thread's Suspend() method is called, the thread enters the Suspended state. When another thread calls the suspended thread's Resume() method, the thread's state returns to Running. The methods Suspend() and Resume() are deprecated, and you should not use them. (You will receive a compiler warning if you do.) The term deprecated is applied to programming language features that have been superseded by newer techniques and should not be used. Deprecated methods remain in the current version of a language to provide backward compatibility so that older programs will work with the newer version of the software. Later in this chapter, you will learn the currently approved method for suspending and resuming a thread using Monitor class methods.

+   ### TWO TRUTHS AND A LIE: LEARNING ABOUT A Thread's LIFE CYCLE
+   1. A particular Thread might never be Suspended or Aborted.
+   2. A Thread is always Running before it is Aborted.
+   3. A Thread is always Suspended before it is Stopped.
+   *The false statement is 3. A stopped Thread might never have been suspended.*

# UNDERSTANDING THREAD PROPERTIES

Each Thread contains a number of useful properties. Selected properties are listed in Table 15-2.

| Property | Description |
|---|---|
| CurrentThread | Gets the Thread that is currently running |
| IsAlive | Gets the live status of the Thread; returns false if the Thread is Unstarted or Stopped; otherwise returns true |
| IsBackground | Gets or sets a value indicating whether the Thread is a background Thread |
| Name | Gets or sets the name of the current Thread |
| Priority | Gets or sets the scheduling priority of a Thread |
| ThreadState | Gets a value indicating a Thread's state |

Table 15-2 Selected Thread properties

**NOTE** You will learn about priorities later in this chapter.