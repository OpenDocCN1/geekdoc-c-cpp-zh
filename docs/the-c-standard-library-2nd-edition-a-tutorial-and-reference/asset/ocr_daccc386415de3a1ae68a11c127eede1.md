In <queue>, the class queue is defined as follows:

```
namespace std {
    template <typename T,
              typename Container = deque<T>>
    class queue;
}
```

The first template parameter is the type of the elements. The optional second template parameter defines the container that the queue uses internally for its elements. The default container is a deque.

For example, the following declaration defines a queue of strings: `std::queue<std::string> buffer; // string queue`

The queue implementation simply maps the operations into appropriate calls of the container that is used internally (Figure 12.4). You can use any sequence container class that provides the member functions front(), back(), push_back(), and pop_front(). For example, you could also use a list as the container for the elements: `std::queue<std::string, std::list<std::string>> buffer;`

![](bbox=[0.191, 0.415, 0.812, 0.625])

Figure 12.4. Internal Interface of a Queue

# ## 12.2.1 The Core Interface

The core interface of queues is provided by the member functions push(), front(), back() and pop():

+   - `push()` inserts an element into the queue.
+   - `front()` returns the next element in the queue (the element that was inserted first).
+   - `back()` returns the last element in the queue (the element that was inserted last).
+   - `pop()` removes an element from the queue.