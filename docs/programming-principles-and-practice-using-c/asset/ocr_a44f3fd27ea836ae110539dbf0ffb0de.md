# B.4.6 Stack and queue operations

The standard vector and deque provide efficient operations at the end (back) of their sequence of elements. In addition, list and deque provide the equivalent operations on the start (front) of their sequences:

| Stack and queue operations |
| :--- |
| c.push_back(x) | Add x to the end of c. |
| c.pop_back() | Remove last element from c. |
| c.push_front(x) | Add x to before first element (list and deque only). |
| c.pop_front() | Remove first element from c (list and deque only). |

Note that push_front() and push_back() copy an element into a container. This implies that the size of the container increases (by one). If the copy constructor of the element type can throw an exception, a push can fail.

Note that pop operations do not return a value. Had they done so, a copy constructor throwing an exception could have seriously complicated the implementation. Use front() and back() (§B.4.5) to access stack and queue elements. We have not recorded the complete set of requirements here; feel free to guess (your compiler will usually tell you if you guessed wrong) and to consult more detailed documentation.

# B.4.7 List operations

Containers provide list operations:

| List operations |
| :--- |
| q=c.insert(p,x) | Add x before p. |
| q=c.insert(p,n,x) | Add n copies of x before p. |
| q=c.insert(p,first,last) | Add elements from [first:last) before p. |
| q=c.erase(p) | Remove element at p from c. |
| q=c.erase(first,last) | Erase [first:last) of c. |
| c.clear() | Erase all elements of c. |

For insert() functions, the result, q, points to the last element inserted. For erase() functions, q points to the element that followed the last element erased.

# B.4.8 Size and capacity

The size is the number of elements in the container; the capacity is the number of elements that a container can hold before allocating more memory: