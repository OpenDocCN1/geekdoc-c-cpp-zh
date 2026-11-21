```
lock_guard< mutex > lq(l);
emptySpots_q.push(x);
full.notify_one();
}
// ...
template <typename T>
void Producer<T>::operator()() {
    while (numProducts.try_acquire()) {
        T item = (*producer)();
        T* aux = mon->canPut();
        *aux = item;
        mon->donePutting(aux);
    }
}
// ...
template <typename T>
void Consumer<T>::operator()() {
    while (numProducts.try_acquire()) {
        T* aux = mon->canGet();
        T item = *aux; // take the item out
        mon->doneGetting(aux);
        (*consumer)(item);
    }
}
```

The key points of the solution in Listing 3.33 are:

+   * The Monitor class provides two pairs of methods:
+     * canPut and donePutting for Producer threads and
+     * canGet and doneGetting for Consumer threads.
+   * The bodies of these methods essentially contain the two halves (unevenly divided)
+   of the put and get methods, respectively, of Listing 3.32.
+   * The canPut and canGet methods return pointers to buffer locations that can be
+   used for storage or retrieval of resources. The in, out, and count variables are
+   no longer necessary as they would introduce a race condition. Instead the typical
+   FIFO queue operations push, front, and pop are used to hold and extract the buffer
+   elements from queues emptySpots_q and item_q.
+   * All the addresses of the initially empty buffer elements are placed in the
+   emptySpots_q queue via the Monitor constructor (lines 24 and 25). The buffer
+   is still allocated and freed as an array for convenience.
+   * The Producer and Consumer threads can take their time to store or extract a re-
+   source after the canPut and canGet methods return. The Monitor is able to serve
+   other threads at that time.
+   * The donePutting/doneGetting methods require the address of the buffer element
+   that was placed/removed from the buffer, as illustrated on lines 79 and 89 of
+   the operator() methods. Once the corresponding queues are updated, a waiting
+   Consumer/Producer is alerted via the empty/full condition variables.