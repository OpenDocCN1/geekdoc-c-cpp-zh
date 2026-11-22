Listing 7-19, which is taken from Listings 7-23, 7-24, and 7-25 at the end of the chapter, traverses through the linked list until the pointer pHead has the value NULL.

The parallel versions use techniques that have been described earlier in this chapter.

# Serial Iteration of the Linked List

Listing 7-19 shows the serial code to iterate through the linked list. You can find the complete version in the source code at the end of this chapter.

```
LISTING 7-19: Serial iteration of linked list
// linked list iteration
void RunThoughtLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        Work(pHead);
        pHead = pHead->next;
    }
}
```

![](bbox=[0.1, 0.29, 0.14, 0.36])

code snippet Chapter7/7-19.cpp

# Parallel Iteration of the Linked List

Listings 7-20, 7-21, and 7-22 show how to parallelize the linked list iteration using Cilk Plus, OpenMP, and TBB, respectively. All three listings follow the same strategy:

+   - The iteration of the linked list is done in serial.
+   - As each node is visited, a task that runs the function Work() is launched.
+   - The tasks can run in parallel.

```
LISTING 7-20: Linked list iteration using Cilk Plus
#include <cilk/cilk.h>
// linked list iteration
void RunThoughtLinkedList()
{
    node *pHead = Head;
    while(pHead != NULL)
    {
        cilk_spawn Work(pHead);
        pHead = pHead->next;
    }
}
```

code snippet Chapter7/7-20.cpp