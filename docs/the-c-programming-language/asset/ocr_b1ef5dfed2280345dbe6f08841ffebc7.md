```
~~~cpp
public:
    explicit stack(const C&); // copy from container
    explicit stack(C&& = C());    // move from container

    // default copy, move, assignment, destructor

    template<typename A>
        explicit stack(const A& a);    // default container, allocator a
    template<typename A>
        stack(const C& c, const A& a);    // elements from c, allocator a
    template<typename A>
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
    void pop() { c.pop_back(); }    // pop the last element

    template<typename... Args>
    void emplace(Args&&... args)
    {
        c.emplace_back(std::forward<Args>(args)...);
    }

    void swap(stack& s) noexcept(noexcept(swap(c, s.c)))
    {
        using std::swap;    // be sure to use the standard swap()
        swap(c,s.c);
    }
protected:
    C c;
};
~~~
```

That is, a `stack` is an interface to a container of the type passed to it as a template argument. A `stack` eliminates the non-stack operations on its container from the interface, and provides the conventional names: `top()`, `push()`, and `pop()`.

In addition, `stack` provides the usual comparison operators (`==`, `<`, etc.) and a nonmember `swap()`.

By default, a `stack` makes a `deque` to hold its elements, but any sequence that provides `back()`, `push_back()`, and `pop_back()` can be used. For example:

```
~~~cpp
stack<char> s1;            // uses a deque<char> to store elements
stack<int,vector<int>> s2; // uses a vector<int> to store elements
~~~
```