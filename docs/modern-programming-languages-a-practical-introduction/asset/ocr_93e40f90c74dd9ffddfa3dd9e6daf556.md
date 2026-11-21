# 14.5 Current Heap Links

To the heap managers of the previous section, the running program was nothing more than a source of allocate and deallocate requests. This section will show some tricks available to heap managers that have a bit more awareness of what the running program does with the heap addresses allocated to it. In particular, it will look at heap managers that make use of the running program's current heap links:

A current heap link is a memory location where a value is stored that the running program will use as a heap address.

Information about current heap links can be extremely valuable to heap managers, allowing tricks like heap compaction and garbage collection. You will see more about such tricks presently. First, consider the basic problem of tracing current heap links.

# Tracing Current Heap Links

To illustrate what a heap manager has to do to trace current heap links, consider a Java main method starting with this code:

```
IntList a = new IntList(null);
int b = 2;
int c = 1;
a = a.cons(b);
a = a.cons(c);
```

Recall from Chapter 13 that an IntList object represents a list of integers. It contains a reference to the head of a linked list of ConsCell objects, one for each integer in the list. A Java language system can put activation records in a stack, but must put objects in a heap. So after the five statements have executed, memory looks like this:

![](bbox=[0.47, 0.59, 0.76, 0.83])