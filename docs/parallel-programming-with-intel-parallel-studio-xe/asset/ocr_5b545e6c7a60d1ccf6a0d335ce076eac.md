![](bbox=[0.15, 0.11, 0.81, 0.28])

# FIGURE 8-6: The Timeline view

The two horizontal bars are the two threads that were running. The four diamond markers show the time where the six events (X7 to X12) happened. Events X9 and X10 are located at the first diamond. If you hover the mouse over the diamond markers, the names of the events are displayed. If you then examine the locks associated with these six events, by looking at the code displayed in the Code Locations pane (as in Figure 8-5), the sequence of events looks like this:

+   First event, x9, Thread 0: Allocation Site - lock1
+   Second event, x10, Thread 0: Allocation Site - lock2
+   Third event, x7, Thread 0: Lock Owned - lock1
+   Fourth event, x11, Thread 1: Lock Owned - lock1
+   Fifth event, x12, Thread 0: Lock Wanted - lock2
+   Sixth event, x8, Thread 1: Lock Wanted - lock2

You immediately should be suspicious of what you see:

+   Apparently both threads own lock1 (at events X7 and X11). This is impossible; two threads cannot own the same lock at the same time.
+   No thread owns lock2, yet the lock is wanted at X12 and x8.

Something must be really wrong with the program. With a bit more investigation you will realize that the cause of the problem is the order in which the locks are being used when calling the SafeAdd() function. The order of the locks has been accidentally swapped in Lines 48 and 61 of Listing 8-4:

```
Listing 8-4:
48: SafeAdd(sum1, sum2, lock1, lock2);
61: SafeAdd(sum1, sum2, lock2, lock1);
```

You can resolve the deadlock problem relatively easily. If both threads use the same locks in the same order, no deadlock will result. By changing the order of the parameters lock1 and lock2 so that both calls to SafeAdd() use them in the same sequence, you can fix the deadlock:

```
48: SafeAdd(sum1, sum2, lock1, lock2);
61: SafeAdd(sum1, sum2, lock1, lock2);
```

This was a relatively simple case. However, deadlocks can be very difficult to detect without the right tools, which is where the use of Inspector XE comes into its own.