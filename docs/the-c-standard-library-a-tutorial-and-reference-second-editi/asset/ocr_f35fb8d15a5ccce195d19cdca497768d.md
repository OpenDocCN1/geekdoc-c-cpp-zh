```
protected:
    Container c;          // container
public:
    bool        empty() const       { return c.empty(); }
    size_type   size() const        { return c.size(); }
    void        push(const value_type& x) { c.push_back(x); }
    void        push(value_type&& x)      { c.push_back(move(x)); }
    void        pop()               { c.pop_back(); }
    value_type& top()               { return c.back(); }
    const value_type& top() const   { return c.back(); }
    template <typename... Args>
    void emplace(Args&&... args) {
        c.emplace_back(std::forward<Args>(args)...); }
    void swap(stack& s) ... { swap(c,s.c); }
    ...
};
```

See Section 12.4, page 645. for details of the provided members and operations.

# 12.2 Queues

The class queue<> implements a queue (also known as FIFO). With push(), you can insert any number of elements (Figure 12.3). With pop(), you can remove the elements in the same order in which they were inserted ("first in, first out"). Thus, a queue serves as a classic data buffer.

![](bbox=[0.15, 0.6, 0.85, 0.75])

Figure 12.3. Interface of a Queue

To use a queue, you must include the header file <queue>:

```
#include <queue>
```