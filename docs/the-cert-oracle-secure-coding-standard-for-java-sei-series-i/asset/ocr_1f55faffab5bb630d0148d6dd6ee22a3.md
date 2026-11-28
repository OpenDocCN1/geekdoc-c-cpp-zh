Similarly, the await() method of the Condition interface must also be invoked inside a loop. According to the Java API [API 2006], Interface Condition:

When waiting upon a Condition, a “spurious wakeup” is permitted to occur, in general, as a concession to the underlying platform semantics. This has little practical impact on most application programs as a Condition should always be waited upon in a loop, testing the state predicate that is being waited for. An implementation is free to remove the possibility of spurious wakeups, but it is recommended that applications programmers always assume that they can occur and always wait in a loop.

New code should use the java.util.concurrent.locks locks and concurrency utilities in place of the wait/notify mechanism. However, legacy code that complies with the other requirements of this rule is permitted to depend on the wait/notify mechanism.

# Noncompliant Code Example

This noncompliant code example invokes the wait() method inside a traditional if block and fails to check the postcondition after the notification is received. If the notification were accidental or malicious, the thread could wake up prematurely.

```
```
synchronized (object) {
 if (<condition does not holds>) {
 object.wait();
 }
 // Proceed when condition holds
}
```
```

# Compliant Solution

This compliant solution calls the wait() method from within a while loop to check the condition both before and after the call to wait().

```
```
synchronized (object) {
 while (<condition does not hold>) {
 object.wait();
 }
 // Proceed when condition holds
}
```
```

Invocations of the java.util.concurrent.locks.Condition.await() method must also be enclosed in a similar loop.