unlocked (also described as being off, reset or cleared), LOCKASGN creates the lock and sets it to off. LOCKON switches the lock on, if it was off, or suspends the task if it was on. In the latter case the task will wait in suspension until the lock is cleared by some other task. At this point all tasks which were waiting for the lock to be cleared continue execution. LOCKOFF switches the lock off unconditionally, and LOCKREL eliminates the lock and releases the identifier assigned to the lock, which may then be used for other purposes. Thus locks with the same name (i.e. using the same key) may be put around many critical sections of code in different tasks by writing

```
LOCKON (name)
```

```
<code: e.g. S = S + 1>
```

```
LOCKOFF (name)
```

but the important feature to remember is that the mechanisms work as though there is only one key for each lock name. This ensures that only one of the locked (or protected) segments may be executed at a time. In general such protected sections of code should be kept to a minimum, because locks force the code segments to execute sequentially. Some CPUs will become idle waiting for the key to the lock, and the whole point and advantage of parallel processing on multiple CPUs is lost.

Another cause for communication between tasks may be the need to establish a certain sequence of events between two interacting tasks. The following synchronisation primitives are provided by the multi-tasking software:

+   - CALL EVASGN (name)
+   - CALL EVWAIT (name)
+   - CALL EVPOST (name)
+   - CALL EVLEAR (name)
+   - CALL EVREL (name)

where name is an integer variable associated with the occurrence of an event. EVASGN defines the existence of an event called name which has two possible states: posted (i.e. it has happened) or cleared (or not posted, i.e. it has not yet happened). EVWAIT checks the status of the event. If it is not posted the calling program is suspended and waits until it is, alternatively if it is posted the program proceeds. EVLEAR clears the posted event and, since EVWAIT does not change the status of an event, it is normally called immediately after EVWAIT. EVREL eliminates the event, and releases the