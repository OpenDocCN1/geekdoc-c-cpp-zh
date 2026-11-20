+   array implementation of bounded queue

+   code example:

```
// bounded queue
template <class T> Queue {
   // ...
   T* start_; // start of array for queue elements
   T* end_; // end of array for queue elements
   T* head_; // pointer to element at front of queue
   T* tail_; // pointer to back of queue
   std::size_t size_; // number of entries in queue
};
```

+   array used in circular fashion

+   queue is empty if size_ is zero

+   queue is full if size_ equals max_size

+   if queue not full, enqueue operation places element at tail_ and then increments tail_ with wraparound and increments size_

+   if queue not empty, dequeue operation increments head_ with wraparound and decrements size_

+   front operation provides access to *head_