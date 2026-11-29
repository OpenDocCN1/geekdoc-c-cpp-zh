# 5.3.5.1 future and promise

The important point about **future** and **promise** is that they enable a transfer of a value between two tasks without explicit use of a lock; “the system” implements the transfer efficiently. The basic idea is simple: When a task wants to pass a value to another, it puts the value into a **promise**. Somehow, the implementation makes that value appear in the corresponding **future**, from which it can be read (typically by the launcher of the task). We can represent this graphically: ptg10564057

```
task1:
task2:
set_value()
get()
future
promise
set_exception()
value
```

If we have a **future<X>** called fx, we can **get()** a value of type X from it: **X v = fx.get(); // if necessary, wait for the value to get computed** If the value isn’t there yet, our thread is blocked until it arrives. If the value couldn’t be computed, **get()** might throw an exception (from the system or transmitted from the task from which we were trying to **get()** the value).