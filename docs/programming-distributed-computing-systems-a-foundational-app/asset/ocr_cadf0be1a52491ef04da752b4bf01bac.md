```
Cell c = new Cell("hello");
token t = c <- get() @
c <- set("world");
standardOutput <- print(t);
```

In this new version of the code, completion of the `get` message will set the token `t` to its return value. The `set` message will wait until token `t` has been resolved (because of the `@` syntax). Furthermore, the `print` message will also wait for the completion of `get` due to the causality imposed by its argument, token `t`. As desired, there is no causality between messages `set` and `print` anymore.

# 9.4.2 Mutual Exclusion in SALSA

Two actors can mutually exclude themselves from accessing a shared resource concurrently, i.e., they can ensure that only one of them is using the resource at a given point in time, by using a _semaphore_ as follows:

```
behavior Semaphore {
UniversalActor holder = null;
boolean get(UniversalActor holder) {
if (this.holder == null) {
this.holder = holder;
return true;
} else return false;
}
void release() { this.holder = null; }
}
```

The semaphore contains a state that represents who currently holds access to the shared resource, or `null` if the resource is available. The semaphore replies `true` to the customer requesting access if allowed, and `false` otherwise.

A customer that keeps trying to get access to the shared resource may be encoded as follows:

```
behavior Customer {
Semaphore sem;
Customer(Semaphore sem) {
this.sem = sem;
}
```