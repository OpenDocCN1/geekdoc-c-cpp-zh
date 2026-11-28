state and publication of partially initialized objects. See rule TSM03-J for additional information.

# Noncompliant Code Example (Thread)

This noncompliant code example starts a thread inside the constructor.

```
final class ThreadStarter implements Runnable {
  public ThreadStarter() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

The new thread can access the this reference of the current object [Goetz 2002], [Goetz 2006a]. Notably, the Thread() constructor is alien to the ThreadStarter class.

# Compliant Solution (Thread)

This compliant solution creates and starts the thread in a method rather than in the constructor.

```
final class ThreadStarter implements Runnable {
  public void startThread() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

# Exceptions

TSM01J-EX0: It is safe to create a thread in the constructor, provided the thread is not started until after object construction is complete, because a call to start() on a thread happens-before any actions in the started thread [JLS 2005].