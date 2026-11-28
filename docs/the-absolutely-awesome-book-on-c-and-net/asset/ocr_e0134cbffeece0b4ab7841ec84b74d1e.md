Let's imagine that two threads invoke it, trying to transfer some amount in the opposite direction. They could cause a deadlock, i.e. reach a situation in which each thread is holding a lock on one bank account and waiting for the lock on the other bank account to be released:

![](bbox=[0.1, 0.17, 0.9, 0.43])

Figure 3: Deadlock caused by locking the same object in different contexts

The withdraw method which creates a lock on its own internal lock object would avoid this issue. In that case, each of the four method invocations would lock a different object and the threads would not have to wait for existing locks to be released.

That's one of the reasons why each lock object should only be used for its own well-defined scenario.

It could still be in two different methods if they both access the same resource. The important part is that the lock object should not be accessible to external code that's not under our control, which could otherwise misuse it and cause problems.