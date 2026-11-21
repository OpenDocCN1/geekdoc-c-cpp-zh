threads. In that case, calls to these functions could be interlaced, and they will no longer work properly as originally written above. For example, consider what might happen if the following two pieces of code could be executed at the same time:

```
// thread A
String newerr = SetError( "A" );
newerr += " (set by A)";
cout << newerr << endl;
```

```
// thread B
String newerr = SetError( "B" );
newerr += " (set by B)";
cout << newerr << endl;
```

There are many ways in which this can go wrong. Here's one: Say thread A is running and, inside the SetError( "A" ) call, gets as far as setting err to "1. " before the operating system decides to preempt it and switch to thread B. Thread B executes completely; then thread A is reactivated and runs to completion. The output would be

2: B (12:01:09.125) (set by B)
2: B (12:01:09.125A) (12:01:09.195) (set by A)

It's easy to invent situations that produce even stranger output,1 but in reality you'd be lucky to get anything this sensible. Because a thread's execution can be preempted anywhere, including right in the middle of a String operation, such as String::operator+() itself, you're far more likely to see just intermittent crashes, as String member functions on different threads attempt to update the same String object at the same time. (If you don't see this problem right away, try writing those String member functions and see what happens if their execution gets interleaved.)

The way to correct this is to make sure that only one thread can be working with the shared resources at a time. We prevent the functions from getting interleaved by "serializing" them with a mutex or similar device. But who should be responsible for doing the serialization? There are two levels at which we could do it. The main trade-off is that the lower the level at which the work is done, the more locking needs to be done, often needlessly. That's because the lower levels don't know whether acquiring a lock is necessary for a given operation, so they have to do it every time, just in case. Excessive locking is a major concern because acquiring a mutex lock is typically an expensive operation on most systems, approaching or surpassing the cost of a general-purpose dynamic memory allocation.

+   1. [WRONG] Do locking within String member functions. This way, the String class itself assumes responsibility for the thread safety of all its objects. This is a bad choice for

1. Just interrupting a thread between its SetError() call and the following cout statement could affect the ordering of the output (though not the contents). Exercise for the reader: What are the thread-safety issues relating to cout itself, both within the standard iostreams subsystem and within the calling code? Consider first the ordering of partial output.