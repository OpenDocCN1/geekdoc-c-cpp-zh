proach is to avoid fragmentation in the first place. In the example here, we could simply have allocated both Nodes before allocating the message:

```
while(...) {
    Node* n1 = new Node;
    Node* n2 = new Node;
    Message* p = get_input(dev);
    // ... store information in nodes ...
    delete p;
    // ...
}
```

However, rearranging code to avoid fragmentation isn't easy in general. Doing so reliably is at best very difficult and often incompatible with other rules for good code. Consequently, we prefer to restrict the use of free store to ways that don't cause fragmentation in the first place. Often, preventing a problem is better than solving it.

![](bbox=[0.08, 0.47, 0.13, 0.52])

# TRY THIS

Complete the program above and print out the addresses and sizes of the objects created to see if and how “holes” appear on your machine. If you have time, you might draw memory layouts like the ones above to better visualize what’s going on.

# 25.3.2 Alternatives to general free store

So, we mustn't cause fragmentation. What do we do then? The first simple observation is that new cannot by itself cause fragmentation; it needs delete to create the holes. So we start by banning delete. That implies that once an object is allocated, it will stay part of the program forever.

![](bbox=[0.86, 0.7, 0.9, 0.73])

In the absence of delete, is new predictable; that is, do all new operations take the same amount of time? Yes, in all common implementations, but it is not actually guaranteed by the standard. Usually, an embedded system has a startup sequence of code that establishes the system as “ready to run” after initial power-up or restart. During that period, we can allocate memory any way we like up to an allowed maximum. We could decide to use new during startup. Alternatively (or additionally) we could set aside global (static) memory for future use. For reasons of program structure, global data is often best avoided, but it can be sensible to use that language mechanism to pre-allocate memory. The exact rules for this should be laid down in a coding standard for a system (see §25.6).