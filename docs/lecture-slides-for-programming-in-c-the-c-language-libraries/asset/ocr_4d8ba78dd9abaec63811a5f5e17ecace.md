+   stack can be efficiently implemented using node-based singly-linked list

code example:

```
```cpp
// stack node
template <class T> struct Node {
    Node* next_; // pointer to next node in stack
    T elem_; // element data
};
// stack
template <class T> class Stack {
    // ...
    Node<T>* top_; // pointer to node at top of stack
};
```
```

+   only need list to be singly linked (as opposed to doubly linked), since all insertions and removals performed at start of list (i.e., top of stack)