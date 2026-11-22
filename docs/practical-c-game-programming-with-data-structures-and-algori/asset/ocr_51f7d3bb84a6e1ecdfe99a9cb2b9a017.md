# Sort

The vector implementation also provides a handy sort( ) function to sort the vector:

```
std::vector<int> numbers = { 5, 2, 9, 1, 5, 6 };
std::sort(numbers.begin(), numbers.end());
```

This example will sort the vector into {1 2 5 5 6 9}.

# List

For our Demo2b project, if we want the flexibility to easily remove a bunch of enemies and spawn several new ones, a linked list might be a better choice of data structure.

A linked list is a linear data structure in which elements are not stored in contiguous memory locations. Instead, the elements are connected using pointers shown in Figure 2.12:

![](bbox=[0.24, 0.395, 0.76, 0.485])

Figure 2.12 – Linked list uses the “Next” pointer to find the next element

A linked list can be initialized by creating a head element with a reference to the first element. Each subsequent element contains its data and a pointer to the next node. A simple linked list only has a pointer to the next element, and the last element’s pointer is set to NULL.

There are also other variations of the linked list. A double-linked list features two pointers connecting the elements: one pointing to the next element, and another pointing to the previous element as shown in Figure 2.13. This allows fast traversal in either forward or backward order.

![](bbox=[0.24, 0.675, 0.76, 0.785])

Figure 2.13 – Double linked list connect to both the previous and the next elements