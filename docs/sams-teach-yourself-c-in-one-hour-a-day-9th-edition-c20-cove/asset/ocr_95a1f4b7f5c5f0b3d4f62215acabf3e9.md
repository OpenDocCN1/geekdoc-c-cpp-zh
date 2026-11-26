| Function | Description | Example |
| :--- | :--- | :--- |
| push() | Inserts an element at the back of the queue (that is, at the last position) | `numsInQ.push(10);` |
| pop() | Removes the element at the front of the queue (that is, at the first position) | `numsInQ.pop();` |
| front() | Returns a reference to the element at the front of the queue | `cout << "Element at front: " << numsInQ.front();` |
| back() | Returns a reference to the element at the back of the queue (that is, the last inserted element) | `cout << "Element at back: " << numsInQ.back();` |
| empty() | Tests whether the queue is empty; returns a Boolean value | `if(numsInQ.empty()) cout << "Queue is empty!";` |
| size() | Returns the number of elements in the queue | `size_t numElements = numsInQ.size();` |

The STL `queue` class does not feature functions such as `begin()` and `end()`, which are supplied by most STL containers, including the underlying `deque`, `vector`, or `list` containers, as used by the `queue` class. This is by intention so that the only permissible operations on a queue are those that comply with the queue's behavioral characteristics.