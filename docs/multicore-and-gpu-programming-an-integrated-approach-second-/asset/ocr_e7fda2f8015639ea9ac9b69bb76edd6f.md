Its key points are the following:

+   - Both the Producer and Consumer classes are defined as generic types (templates), capable of handling any class of resource.
+   - Class invariants such as the semaphores, buffer reference, and the in/out indices are declared as static members of each class (lines 11–16 and 49–54) and are initialized by the init() static methods. The latter are called before any thread can be spawned (lines 110–111) and once the main function allocates all the necessary data.
+   - The resource-specific parts, i.e., the creation and consumption of the handled items, is done by two functions, pointers to which are passed as parameters to the init() class methods. The actual functions used in the code are just stubs.
+   - The avail and buffSlots semaphores are shared between both classes, and that is why they have to be declared outside of them. In contrast, the i1 and i2 mutexes are class-specific, declared on lines 13 and 51, respectively.
+   - Static template function pointer syntax in C++ forces the specialization of lines 82–83. For use with another concrete data type T, the int specifier in these lines must be replaced by T.
+   - Thread objects are managed by using an array of unique pointers (line 105). Since the producer and consumer functors are also managed by pointers, we pass their reference to the thread constructors, using std::ref (lines 118 and 122).

(b) The number of iterations is determined at run-time.

In this case we can have an arrangement similar to:

```
... static volatile bool *exitflag; // declared as a pointer to allow <- sharing between classes ... void Producer<T>::run() { while (*exitflag == false) { ...
```

But another issue comes up: threads cannot terminate unless they are able to check the status of the shared exitFlag. How can we wake up threads which may be blocked in a semaphore’s queue when termination is detected? Unblocking threads requires that the corresponding semaphores are incremented, permitting threads to resume execution.

An obvious choice for this task is to assign it to the first thread that detects the end of the execution. In the implementation partly shown for brevity, in Listing 3.14 the termination is triggered by the consume function and detected by one of the Consumer threads which proceeds to set the termination flag to true (line 66).