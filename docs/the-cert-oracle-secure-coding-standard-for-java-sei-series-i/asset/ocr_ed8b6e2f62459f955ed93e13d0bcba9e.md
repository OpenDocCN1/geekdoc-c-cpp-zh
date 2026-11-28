# # THI00-J. Do not invoke Thread.run()

Thread startup can be misleading because the code can appear to be performing its function correctly when it is actually being executed by the wrong thread. Invoking the `Thread.start()` method instructs the Java runtime to start executing the thread's `run()` method using the started thread. Invoking a `Thread` object's `run()` method directly is incorrect. When a `Thread` object's `run()` method is invoked directly, the statements in the `run()` method are executed by the current thread rather than by the newly created thread. Furthermore, if the `Thread` object was constructed by instantiating a subclass of `Thread` that fails to override the `run()` method rather than constructed from a `Runnable` object, any calls to the subclass's `run()` method would invoke `Thread.run()`, which does nothing. Consequently, programs must not directly invoke a `Thread` object's `run()` method.

# ## Noncompliant Code Example

This noncompliant code example explicitly invokes `run()` in the context of the current thread.

```
```java
public final class Foo implements Runnable {
    @Override public void run() {
        // ...
    }

    public static void main(String[] args) {
        Foo foo = new Foo();
        new Thread(foo).run();
    }
}
```
```

The newly created thread is never started because of the incorrect assumption that `run()` starts the new thread. Consequently, the statements in the `run()` method are executed by the current thread rather than by the new thread.

# ## Compliant Solution

This compliant solution correctly uses the `start()` method to tell the Java runtimes to start a new thread.