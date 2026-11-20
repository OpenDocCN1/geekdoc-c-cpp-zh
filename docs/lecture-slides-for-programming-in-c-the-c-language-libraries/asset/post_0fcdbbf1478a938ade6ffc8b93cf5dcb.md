
## Array-Based Lists

- can represent list with array
- code example:

```
template <class T> class Iterator {
  // ...
  T* ptr_; // pointer to referenced element
};

template <class T> class List {
  // ...
  T* start_; // pointer to start of element data
  T* finish_; // pointer to end of element data
  T* end_; // pointer to end of allocated storage
};
```

- array capacity (i.e., allocated size) is end_ - start_
- array size (i.e., number of elements) is finish_ - start_

## Array-Based Lists: Diagram

List
start_
finish_
end_

Array of T
x0
x1
...
x_{n-1}
x_n
x_{n+1}
...
x_{m-1}

Iterator
ptr_

## Remarks on Array-Based Lists

### advantages:

- elements stored contiguously in memory (which is cache friendly)
- no per-element storage overhead
- can insert at end of list in amortized O(1) time
- can remove at end of list in O(1) time
- can access element in any position in O(1) time
- (random-access) iterator has storage cost of one pointer

### disadvantages:

- cannot insert or remove at start or arbitrary position in O(1) time
- if capacity of array exceeded, memory reallocation and copying required
- if array can be reallocated, insert at end can only at best guarantee amortized (not worst-case) O(1) time
- if array reallocated, element references invalidated
- useful when insertion and removal only performed at end of list and stable references to elements not needed

- singly-linked list is node-based implementation of list where each node tracks its successor (but not predecessor)
- null pointer used as sentinel value to denote “no such node”; for example, null pointer used to indicate:
  - no successor node for last node in list
  - no head (i.e., first) node for empty list
- for singly-linked list, insertion and removal normally defined to take place at position *after* that specified by iterator
- to specify insertion or removal at start of list requires “before-begin” iterator

```cpp
// list node
template <class T> struct Node {
    Node* next_; // pointer to next node in list
    T elem_; // element data
};

// list
template <class T> class List {
    // ...
    Node<T>* head_; // pointer to first node in list
    std::size_t size_; // number of elements in list
};

// iterator
template <class T> class Iterator {
    // ...
    Node<T>* node_; // pointer to node with referenced element
    Node<T>** head_;
    // if before begin, pointer to list head pointer
    // otherwise, null
};
```

## Singly-Linked List: Diagram

List
head_ [ ]
size_ 3

Node
next_ [ ]
elem_ [ ]

Node
next_ [ ]
elem_ [ ]

Node
next_ 0
elem_ [ ]

Iterator
node_ [ ]
head_ [ ]

## Remarks on Singly-Linked Lists

### advantages:

- can insert element after (but not before) particular position in O(1) time
- can remove element at start of list in O(1) time
- no capacity exceeded problem like with array
- reduced memory cost relative to doubly-linked list as consequence of node not tracking predecessor
- element references are stable
- can find successor in list in O(1) time

### disadvantages:

- element data not contiguous in memory
- has per-element storage overhead (1 pointer for successor)
- cannot insert element before particular position in O(1) time
- cannot remove element at arbitrary position in O(1) time
- cannot efficiently iterate backwards over elements in list
- cannot find predecessor in list in O(1) time
- (forward) iterator requires two pointers for state (due to need for “before-begin” iterator)

typically useful when insertions and removals always performed at start of list

- singly-linked list with header node is node-based implementation of list where each node tracks its successor (but not predecessor)
- null pointer used as sentinel value to denote “no such node”; for example, null pointer used to indicate:
  - no successor for last node in list
  - no head node for empty list
- header node used as placeholder for one-before start of list (i.e., “before-begin” position)

```cpp
// list node base class
struct node_base {
    // ...
    node_base* next_;
};

// list node derived class (with list element)
template <class T> struct node : public node_base {
    T elem_;
};

// list iterator class
template <class T> class slist_iter {
    // ...
    node_base* node_;
};

// list class
template <class T> class list {
    // ...
    node_base node_;
    std::size_t size_;
};
```

## Singly-Linked List With Header Node: Diagram

List
node_ next_
size_ 3

Node
next_
elem_

Node
next_
elem_

Node
next_ 0
elem_

Iterator
node_

## Remarks on Singly-Linked List With Header Node

- advantages and disadvantages mostly similar to those of classic singly-linked list
- effectively no memory cost for header node over standard singly-linked list
- use of header node facilitates more efficient iterator type
- in absence of header node, special representation of before-begin iterator needed
- this causes problems for efficient implementation of forward iterator
- use of header node avoids this problem
- (forward) iterator can be implemented with single pointer as state
- typically, singly-linked list with header node used to implement `std::forward_list`

- doubly-linked list: node-based implementation of list where each node tracks both its successor and predecessor
- null pointer used as sentinel value to indicate “no such node”; for example, null pointer used to indicate:
  - no successor for last node in list
  - no predecessor for first node in list
  - no head or tail node for empty list

## Doubly-Linked Lists: Code

```
// list node class
template <class T> struct Node {
    Node* next_; // pointer to next node in list
    Node* prev_; // pointer to previous node in list
    T elem_; // element
};

// iterator class
template <class T> class Iterator {
    // ...
    Node<T>* node_; // node of referenced element
    Node<T>** tail_; // pointer to tail pointer of list
};

// list class
template <class T> class List {
    // ...
    Node<T>* head_; // pointer to first node in list
    Node<T>* tail_; // pointer to last node in list
    std::size_t size_; // number of elements in list
};
```

## Doubly-Linked List: Diagram

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1501_0.png)

### advantages:

- stable references to elements
- can insert or remove at arbitrary position in O(1) time
- no capacity-exceeded problem like in array case
- can find successor and predecessor in O(1) time
- can efficiently iterate both forwards and backwards over elements in list

### disadvantages:

- elements not stored contiguously in memory
- per-element storage overhead (2 pointers)
- relative to singly-linked list, has greater per-element storage overhead (1 additional pointer for predecessor)
- iterator storage cost is more than single pointer (i.e., 2 pointers)

most useful for lists where insertion and removal can happen anywhere in list

## Doubly-Linked List With Sentinel Node

- list has one dummy node called sentinel node and zero or more regular (i.e., non-sentinel) nodes
- list object itself has sentinel node as member
- each regular node is associated with list element
- sentinel node is not associated with any list element
- each (regular and sentinel) node has pointer to its successor and predecessor
- if list not empty, successor of sentinel node is node corresponding to first element in list; otherwise, successor is sentinel node itself
- if list not empty, predecessor of sentinel node is node corresponding to last element in list; otherwise, predecessor is sentinel node itself
- thus, sentinel and regular nodes effectively form augmented list that is circular
- augmented list never empty, since always contains sentinel node
- augmented list has no beginning or end, since circular
- using sentinel node eliminates many special cases for insertion and removal, which leads to simpler and more efficient code
