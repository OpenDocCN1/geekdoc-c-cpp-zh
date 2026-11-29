opportunities for confusion as different threads look at a value at different times and in different places in the memory hierarchy. For example, my simplified description mentions only a single cache; many popular architectures use a three-level cache. To illustrate, here is a diagram of a possible two-level cache architecture where each core has its own level-2 cache, a pair of cores share a level-1 cache, and all cores share the memory:

![](bbox=[0.12, 0.23, 0.9, 0.36])

Memory ordering is the term used to describe what a programmer can assume about what a thread sees when it looks at a value from memory. The simplest memory order is called *sequentially consistent*. In a sequentially consistent memory model, every thread sees the effects of every operation done in the same order. The order is as if the instructions were done sequentially in a single thread. A thread can still reorder operations, but at every point where another thread might observe a variable, the set of operations performed before and (therefore) the value of the memory location observed must be well defined and the same for all threads. An operation that “observes” a value and thereby forces a consistent view of a memory location is called an *atomic operation* (see §41.5). A simple read or write does not impose an order.

There are many possible sequentially consistent orders for a given set of threads. Consider:

```
```c
// thread 1:                // thread 2:
    char c = 0;              char b = 0;
    extern char b;           extern char c;
void f1()                  void f2()
{
    c = 1;                   b = 1;
    int x = b;               int y = c;
}
```
```

Assuming that the initialization of **c** and **b** is done statically (before any thread starts), there are three possible executions:

```
```text
c = 1;      b = 1;      c = 1;
x = b;      x = c;      b = 1;
b = 1;      b = 1;      x = b;
y = c;      y = b;      y = c;
```
```

The results are **01, 10**, and **11**, respectively. The only result we cannot get is **00**. Obviously, to get a predictable result, you need some form of synchronization of the access to the shared variables.

The sequentially consistent order is just about all a programmer can effectively reason about, but some machine architectures it imposes significant synchronization costs that can be eliminated by relaxing the rules. For example, two threads running on separate cores might decide to initiate the reads of **x** and **y** before the writes of **a** and **b** or at least before the writes had completed. That could give the nonsequentially consistent result **00**. More relaxed memory models allow that.