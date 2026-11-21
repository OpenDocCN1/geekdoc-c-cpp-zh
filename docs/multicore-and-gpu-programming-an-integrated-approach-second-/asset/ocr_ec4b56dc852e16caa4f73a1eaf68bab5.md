![](bbox=[0.25, 0.11, 0.78, 0.6])

FIGURE 4.5 (a) Fine-grained list being accessed by two threads. Thread A is further ahead down the list and has locked nodes “32” and “52”. Thread B cannot proceed until Thread A unlocks node “32”. (b) `erase()` and `insert()` acquired the initial nodes in a different order, a deadlock could occur.

Both nodes are unlocked upon termination of the methods, regardless of the successful or not outcome (lines 52–53 and 87–88).

One last modification to the `list_fine` class compared to `list_coarse` is that `numItems` is now an atomic integer (declared on line 15), to ensure data-race-free operation in the absence of a list lock.

# 4.2.2.3 List using optimistic synchronization

There are two major drawbacks in the fine-grained synchronization list: (a) it still requires a large number of lock–unlock operations, with each causing the kernel to intervene, and (b) threads can form a traffic queue inside the list, with threads unable to pass by one another, even if they eventually act on totally different parts of the list.