```
}
else
    synchronized(a) {
        synchronized(this) {
            this.withdraw(amt);
            a.deposit(amt);
        }
    }
}
```

While it may not be obvious that this code prevents deadlock, it should be obvious that it follows the strategy described above. And any code following this strategy will not deadlock because we cannot create a cycle if we acquire locks according to the agreed-upon partial order.

In practice, methods such as transferTo where we have two instances of the same class are a difficult case to handle. Even in the Java standard library it does not always work well: The StringBuffer class has an append method that is subject to race conditions (bad interleavings) because the only way to avoid it would be to create a possible deadlock. With no clear, efficient solution (buffers do not have unique identifiers like bank accounts), the documentation for StringBuffer indicates that clients of the library must use their own synchronization to prevent calls to append from interleaving with other methods that change the contents or size of a StringBuffer.

Fortunately, there are other situations where preventing deadlock amounts to fairly simple rules about the order in which locks are acquired. Here are two examples:

+   (1) If you have two different types of objects, you can order the locks by the types of data they protect. For example, the documentation could state, “When moving an item from the hash table to the work queue, never try to acquire the queue’s lock while holding the hash table’s lock (the other order is acceptable).”

+   (2) If you have an acyclic data structure such as a tree, you can use the references in the data structure to define the locking order. For example, the documentation could state, “If holding a lock for a node in the tree, do not acquire other nodes’ locks unless they are descendents in the tree.”

# 8.7 ADDITIONAL SYNCHRONIZATION PRIMITIVES

So far, the synchronization primitives we have seen are (reentrant) locks, join, and volatile fields. This section describes two more useful primitives—reader/writer locks and condition variables—in detail, emphasizing how they provide facilities that basic locks do not. Then Section 8.7.3 briefly mentions some other primitives.