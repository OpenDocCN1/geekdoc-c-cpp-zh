For example, a memory barrier instruction can be located within the instance() method of the Singleton template adapter class:

```
template <class TYPE>
TYPE *Singleton<TYPE>::instance () {
    TYPE *tmp = instance_;

    #if defined (ALPHA_MP)
    // Insert the CPU-specific memory barrier instruction
    // to synchronize the cache lines on multi-processor.
    asm ("mb");
    #endif /* ALPHA_MP */

    // First check
    if (tmp == 0) {
        // Scoped Locking acquires and releases lock.
        Guard_Thread_Mutex> guard (singleton_lock_);

        // Double check.
        if (tmp == 0) {
            tmp = new TYPE;
        }
    }

    #if defined (ALPHA_MP)
    // Insert a second CPU-specific memory
    // barrier instruction.
    asm ("mb");
    #endif /* ALPHA_MP */

    instance_ = tmp;
    return tmp;
}
```

As long as the Singleton template adapter is used uniformly, it is straightforward to localize the placement of CPU-specific code without affecting applications. Conversely, if the Double-Checked Locking Optimization pattern is hand-crafted into singletons at each point of use much more effort is required to add this CPU-specific code.

Unfortunately, the need for CPU-specific code in implementations of the Double-Checked Locking Optimization pattern makes this pattern inapplicable for Java optimizations. Java's bytecodes are designed to be cross-platform and therefore its JVMs lack a memory barrier instruction that can resolve the problem outlined in this liability.

Additional mutex usage. Regardless of whether a singleton is allocated on-demand, some type of lock, such as the Thread_Mutex used in our