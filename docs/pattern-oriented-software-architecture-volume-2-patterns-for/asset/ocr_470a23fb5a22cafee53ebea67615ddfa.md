The Dynix/PTX operating system applies the Thread-Safe Interface pattern in portions of its kernel.

**Java.** The hash table implementation in java.util.Hashtable uses the Thread-Safe Interface design pattern. Hashtable's interface methods, such as put(Object key, Object value), acquire a lock before changing the underlying data structure, which consists of an array of linked lists. The implementation method rehash() is called when the load threshold is exceeded. A new larger hash table is created, all elements are moved from the old to the new hash table, and the old table is left to the garbage collector. Note that the rehash() method is not protected by a lock, in contrast to the publicly accessible methods such as put(Object key, Object value). Protecting rehash() by a lock would not deadlock the program due to Java's reentrant monitors. It would, however, diminish its performance due to the locking overhead.

A more sophisticated use case was introduced in JDK 1.2 with the Collection classes, which applies the Thread-Safe Wrapper Facade variant to make collection data structures thread-safe. The java.util.Collections takes any class implementing the Map interface and returns a SynchronizedMap, which is a different class implementing Map. The methods of SynchronizedMap do no more than synchronize on an internal monitor and then forward to the method of the original object. Developers can therefore choose between fast or thread-safe variants of data structures, which only need be implemented once.

**Security checkpoints.** You may encounter a real-life variation of the Thread-Safe Interface pattern when entering a country or commercial office building that has a security gate at the border or entrance. To be admitted, you must sign in. After being admitted, other people that you interact with typically trust that you are supposed to be there.

# Consequences

There are three benefits of applying the Thread-Safe Interface pattern:

Increased robustness. This pattern ensures that self-deadlock does not occur due to intra-component method calls.

Enhanced performance. This pattern ensures that locks are not acquired or released unnecessarily.