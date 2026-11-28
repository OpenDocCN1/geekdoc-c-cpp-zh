```
List<Widget> widgetList = new ArrayList<Widget>();

public void widgetOperation() {
    List<Widget> deepCopy = new ArrayList<Widget>();
    synchronized (widgetList) { // Client-side locking
        for (Object obj : widgetList) {
            deepCopy.add(obj.clone());
        }
    }

    for (Widget w : deepCopy) {
        doSomething(w);
    }
}
```

Creating deep copies of the list prevents underlying changes in the original list from affecting the iteration in progress. "Since the clone is thread-confined, no other thread can modify it during iteration, eliminating the possibility of ConcurrentModificationException (The collection still must be locked during the clone operation itself)" [Goetz 2006a]. However, this approach is often more expensive than other techniques. There is also a risk of operating on stale data, which may affect the correctness of the code.

# Compliant Solution (CopyOnWriteArrayList)

The CopyOnWriteArrayList data structure implements all mutating operations by making a fresh copy of the underlying array. It is fully thread-safe and is optimized for cases where traversal operations vastly outnumber mutations. Note that traversals of such lists always see the list in the state it had at the creation of the iterator (or enhanced for loop); subsequent modifications of the list are invisible to an ongoing traversal. Consequently, this solution is inappropriate when mutations of the list are frequent or when new values should be reflected in ongoing traversals.

```
List<Widget> widgetList = new CopyOnWriteArrayList<Widget>();

public void widgetOperation() {
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```