
```
public:
    explicit stack(const C&); // copy from container
    explicit stack(C&& = C{}); // move from container

// default copy, move, assignment, destructor

template<typename A>
    explicit stack(const A& a); // default container, allocator a
    template<typename C2>
    stack(const C2& c, const A& a); // elements from c, allocator a
    stack(C&& c, const A& a);
    stack(C&&, const A&);
    template<typename A>
    stack(const stack&, const A&);
    template<typename A>
    stack(stack&&, const A&);

bool empty() const { return c.empty(); }
size_type size() const { return c.size(); }
reference top() { return c.back(); }
const_reference top() const { return c.back(); }
void push(const value_type& x) { c.push_back(x); }
void push(value_type&& x) { c.push_back(std::move(x)); }
void pop() { c.pop_back(); } // pop the last element

template<typename... Args>
    void emplace(Args&&... args)
    {
        c.emplace_back(std::forward<Args>(args)...);
    }

void swap(stack& s) noexcept(noexcept(swap(c, s.c)))
    {
        using std::swap; // be sure to use the standard swap()
        swap(c,s.c);
    }

protected:
    C c;
};
```

That is, a stack is an interface to a container of the type passed to it as a template argument. A stack eliminates the non-stack operations on its container from the interface, and provides the conventional names: top(), push(), and pop().

In addition, stack provides the usual comparison operators (==, <, etc.) and a nonmember swap().

By default, a stack makes a deque to hold its elements, but any sequence that provides back(), push_back(), and pop_back() can be used. For example:

```
stack<char> s1; // uses a deque<char> to store elements
stack<int, vector<int>> s2; // uses a vector<int> to store elements
```

Often, vector is faster than deque and uses less memory.

Elements are added to a stack using push_back() on the underlying container. Consequently, a stack cannot “overflow” as long as there is memory available on the machine for the container to acquire.

On the other hand, a stack can underflow:

```
void f()
{
    stack<int> s ;
    s.push(2);
    if (s.empty()) {      // underflow is preventable
        // don't pop
    }
    else {                // but not impossible
        s.pop();          // fine: s.size() becomes 0
        s.pop();          // undefined effect, probably bad
    }
}
```

We do not pop() an element to use it. Instead, the top() is accessed and then pop()ed when it is no longer needed. This is not too inconvenient, can be more efficient when a pop() is not necessary, and greatly simplifies the implementation of exception guarantees. For example:

```
void f(stack<char>& s)
{
    if (s.top()=='c') s.pop();   // optionally remove optional initial 'c'
    // ...
}
```

### 31.5.2 queue

Defined in <queue>, a queue is an interface to a container that allows the insertion of elements at the back() and the extraction of elements at the front():

```
template<typename T, typename C = deque<T>>
class queue {
    // like stack ... ISO:23.6.3.1
    void pop() { c.pop_front(); }   // pop the first element
};
```

Queues seem to pop up somewhere in every system. One might define a server for a simple message-based system like this:

```
void server(queue<Message>& q, mutex& m)
{
    while (!q.empty()) {
        Message mess;
        {   lock_guard<mutex> lck(m);   // lock while extracting message
            if (q.empty()) return;      // somebody else got the message
            mess = q.front();
            q.pop();
        } // serve request
    }
}
```

### 31.5.3 priority_queue

A priority_queue is a queue in which each element is given a priority that controls the order in which the elements get to be the top(). The declaration of priority_queue is much like the declaration of queue with additions to deal with a comparison object and a couple of constructors initializing from a sequence:

```
template<typename T, typename C = vector<T>, typename Cmp = less<typename C::value_type>>
class priority_queue { // ISO:23.6.4
protected:
    C c;
    Cmp comp;
public:
    priority_queue(const Cmp& x, const C& c);
    explicit priority_queue(const Cmp& x = Cmp(), C&& = C{});
    template<typename InputIt>
    priority_queue(InputIt b, InputIt e, const Cmp& x, const C& c); // insert [b:e) into c
    ...
};
```

The declaration of priority_queue is found in <queue>.

By default, the priority_queue simply compares elements using the < operator, and top() returns the largest element.

```
struct Message {
    int priority;
    bool operator<(const Message& x) const { return priority < x.priority; }
};
```

```
void server(priority_queue<Message>& q, mutex& m)
{
    while (!q.empty()) {
        Message mess;
        {
            lock_guard<mutex> lck(m); // hold lock while extracting message
            if (q.empty()) return; // somebody else got the message
            mess = q.top();
            q.pop();
        } // serve highest priority request
    }
}
```

This differs from the queue version (§31.5.2) in that Messages with higher priority will get served first. The order in which elements with equal priority come to the head of the queue is not defined. Two elements are considered of equal priority if neither has higher priority than the other (§31.2.21).

Keeping elements in order isn't free, but it needn't be expensive either. One useful way of implementing a priority queue is to use a tree structure to keep track of the relative positions of elements. This gives an O(log(n)) cost of both push() and pop(). A priority_queue is almost certainly implemented using a heap (§32.6.4).

## 31.6 Advice

- [1] An STL container defines a sequence; §31.2.
- [2] Use vector as your default container; §31.2, §31.4.
- [3] Insertion operators, such as insert() and push_back(), are often more efficient on a vector than on a list; §31.2, §31.4.1.1.
- [4] Use forward_list for sequences that are usually empty; §31.2, §31.4.2.
- [5] When it comes to performance, don't trust your intuition; measure; §31.3.
- [6] Don't blindly trust asymptotic complexity measurements; some sequences are short and the cost of individual operations can vary dramatically; §31.3.
- [7] STL containers are resource handles; §31.2.1.
- [8] A map is usually implemented as a red-black tree; §31.2.1, §31.4.3.
- [9] An unordered_map is a hash table; §31.2.1, §31.4.3.2.
- [10] To be an element type for a STL container, a type must provide copy or move operations; §31.2.2.
- [11] Use containers of pointers or smart pointers when you need to preserve polymorphic behavior; §31.2.2.
- [12] Comparison operations should implement a strict weak order; §31.2.2.1.
- [13] Pass a container by reference and return a container by value; §31.3.2.
- [14] For a container, use the ()-initializer syntax for sizes and the {}-initializer syntax for lists of elements; §31.3.2.
- [15] For simple traversals of a container, use a range-for loop or a begin/end pair of iterators; §31.3.4.
- [16] Use const iterators where you don't need to modify the elements of a container; §31.3.4.
- [17] Use auto to avoid verbosity and typos when you use iterators; §31.3.4.
- [18] Use reserve() to avoid invalidating pointers and iterators to elements; §31.3.3, §31.4.1.
- [19] Don't assume performance benefits from reserve() without measurement; §31.3.3.
- [20] Use push_back() (or resize()) on a container rather than realloc() on an array; §31.3.3, §31.4.1.1.
- [21] Don't use iterators into a resized vector or deque; §31.3.3.
- [22] When necessary, use reserve() to make performance predictable; §31.3.3.
- [23] Do not assume that [] range checks; §31.2.2.
- [24] Use at() when you need guaranteed range checks; §31.2.2.
- [25] Use emplace() for notational convenience; §31.3.7.

- [26] Prefer compact and contiguous data structures; §31.4.1.2.
- [27] Use `emplace()` to avoid having to pre-initialize elements; §31.4.1.3.
- [28] A `list` is relatively expensive to traverse; §31.4.2.
- [29] A `list` usually has a four-word-per-element memory overhead; §31.4.2.
- [30] The sequence of an ordered container is defined by its comparison object (by default `<`); §31.4.3.1.
- [31] The sequence of an unordered container (a hashed container) is not predictably ordered; §31.4.3.2.
- [32] Use unordered containers if you need fast lookup for large amounts of data; §31.3.
- [33] Use unordered containers for element types with no natural order (e.g., no reasonable `<`); §31.4.3.
- [34] Use ordered associative containers (e.g., `map` and `set`) if you need to iterate over their elements in order; §31.4.3.2.
- [35] Experiment to check that you have an acceptable hash function; §31.4.3.4.
- [36] Hash function obtained by combining standard hash functions for elements using exclusive or are often good; §14.3.4.
- [37] 0.7 is often a reasonable load factor; §31.4.3.5.
- [38] You can provide alternative interfaces for containers; §31.5.
- [39] The STL adapters do not offer direct access to their underlying containers; §31.5.
