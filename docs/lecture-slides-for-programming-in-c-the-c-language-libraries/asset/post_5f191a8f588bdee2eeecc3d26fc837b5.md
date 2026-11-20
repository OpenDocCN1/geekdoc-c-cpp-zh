
```
// list node base class (which does not have element data)
struct Node_base {
    Node_base* next_; // pointer to next node in list
    Node_base* prev_; // pointer to previous node in list
};

// list node (which has element data)
template <class T> struct Node : public Node_base {
    T elem_; // element data
};

// list
template <class T> class List {
    // ...
    Node_base node_; // sentinel node
};

// list iterator
template <class T> class Iterator {
    // ...
    Node_base* node_; // pointer to referenced node
};
```

## List

node_
next_ [ ]
prev_ [ ]
size_ [ 3 ]

## Node

next_ [ ]
prev_ [ ]
-------
elem_ [ ]

## Node

next_ [ ]
prev_ [ ]
-------
elem_ [ ]

## Node

next_ [ ]
prev_ [ ]
-------
elem_ [ ]

## Iterator

node_ [ ]

## Remarks on Doubly-Linked Lists With Sentinel Node

- advantages and disadvantages mostly similar to those of classic doubly-linked list
- effectively no memory cost for sentinel node over standard doubly-linked list
- sentinel node effectively makes list circular and always nonempty
- sentinel node eliminates special cases caused by empty list and insertion and removal at start and end of list (simplifying code)
- use of sentinel node facilitates more efficient iterator type
- in absence of sentinel node, null pointer would need to be used to indicate end of list
- this causes problems for efficient implementation of bidirectional iterator (namely, consider predecessor operation for iterator that refers to end of list)
- use of sentinel node avoids this problem
- (bidirectional) iterator can be implemented with single pointer as state
- typically, doubly-linked list with sentinel node used to implement std::list

- stack ADT is ADT for container where elements can only be inserted or removed in last-in first-out (LIFO) order
- can only insert and remove elements at top of stack
- operations provided by stack ADT:
  - clear: remove all elements from stack
  - is empty: test if stack is empty
  - top: access element at top of stack (without removing)
  - push: add element to top of stack
  - pop: remove element from top of stack
- stack overflow: attempting to perform push operation when insufficient space available for element being added
- stack underflow: attempting to perform pop operation when stack empty
- example realizations of stack ADT:
  - std::stack
  - boost::lockfree::stack

## Array Implementation of Stack

- stack can be efficiently implemented using array
- code example:

```cpp
template <class T> class Stack {
  // ...
  T* start_; // pointer to start of element storage
  T* end_; // pointer to end of element storage
  T* ptr_; // pointer to next free slot on stack
};
```

- stack empty if ptr_ equals start_
- stack has reached capacity if ptr_ equals end_
- push operation stores element at *ptr_ and then increments ptr_
- pop operation decrements ptr_
- top operation provides access to ptr_[-1]
- due to possibility of exceeding array capacity, cannot guarantee each push operation takes constant time; can only hope for amortized (not worst-case) O(1) time
- memory efficient: only per-element storage cost is element data itself
- cache-efficient: element data is contiguous in memory

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1509_0.png)

### advantages:

- elements stored contiguously in memory
- no per-element storage overhead

### disadvantages:

- if capacity of array exceeded, must reallocate and copy
- if array grown, can only guarantee amortized (not worst-case) O(1) time for push
- if array reallocated, elements references are invalidated

- stack can be efficiently implemented using node-based singly-linked list

code example:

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

- only need list to be singly linked (as opposed to doubly linked), since all insertions and removals performed at start of list (i.e., top of stack)

## Node-Based Implementation of Stack: Diagram

| Stack | | Node | | Node | | Node |
|---|---|---|---|---|---|---|
| top_ | --> | next_ | --> | next_ | --> | next_ 0 |
| size_ 3 | | elem_ | | elem_ | | elem_ |

## Remarks on Node-Based Implementation of Stack

### advantages:

- no capacity-exceeded problem as in array case
- can perform push operation in O(1) time in worst case
- element references are stable

### disadvantages:

- element data not contiguous in memory
- has per-element storage overhead (i.e., 1 pointer for successor)
- relative to array-based implementation, requires more space

- queue ADT is container where elements can only be inserted and removed in first-in first-out (FIFO) order
- elements removed from front (a.k.a. head) of queue
- elements inserted at back (a.k.a. tail) of queue
- operations for queue ADT include:
  - clear: remove all elements from queue
  - is empty: test if queue is empty
  - front: access element at front of queue (without removing)
  - enqueue: insert element at back of queue
  - dequeue: remove element from front of queue
- examples of realizations of queue ADT:
  - std::queue
  - boost::lockfree::queue
- double-ended queue ADT is similar to queue ADT except allows elements to be inserted or removed at either front or back

- array implementation of bounded queue

code example:

```
// bounded queue
template <class T> class Queue {
   // ...
   T* start_; // start of array for queue elements
   T* end_; // end of array for queue elements
   T* head_; // pointer to element at front of queue
   T* tail_; // pointer to back of queue
   std::size_t size_; // number of entries in queue
};
```

- array used in circular fashion
- queue is empty if size_ is zero
- queue is full if size_ equals max_size
- if queue not full, enqueue operation places element at tail_ and then increments tail_ with wraparound and increments size_
- if queue not empty, dequeue operation increments head_ with wraparound and decrements size_
- front operation provides access to *head_

## Queue

### Array of T

start_
end_
head_
tail_
size_ n

x0
x1
...
xn-1

- although only consider queue of bounded size, could extend to unbounded case by using dynamically-resizable array
- advantages:
  - elements stored in contiguous buffer, occupying at most two contiguous regions of memory (i.e., contiguous region with potential hole in middle)
  - can insert and remove in O(1) time
  - can access front element in O(1) time
- disadvantages:
  - queue must be of bounded size
  - relaxing restriction of bounded size raises other issues associated with reallocation of array when capacity exceeded (e.g., worst case enqueue time not O(1), element references not stable)

- array of arrays can be used to implement (unbounded) queue

code example:

```
// how many Ts held in each block?
template <class T> constexpr std::size_t block_size
= sizeof(T) < 512 ? 512 / sizeof(T) : 1;

template <class T> class Iterator {
// ...
T* cur_; // pointer to referenced element
T* first_; // pointer to first element in block
T* last_; // pointer to end element in block
T** node_; // pointer to current block
};

template <class T> class Queue {
// ...
T** map_; // array of block pointers
std::size_t size_; // size of map array
Iterator start_; // iterator for first element in queue
Iterator finish_; // iterator for end element in queue
};
```
