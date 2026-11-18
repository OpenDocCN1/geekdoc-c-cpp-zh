Returns: x.c >= y.c.

# 23.6.3.5 queue specialized algorithms

```
template <class T, class Container>
void swap(queue<T, Container>& x, queue<T, Container>& y) noexcept(noexcept(x.swap(y)));
```

1 Effects: x.swap(y).

# 23.6.4 Class template priority_queue

1 Any sequence container with random access iterator and supporting operations front(), push_back() and pop_back() can be used to instantiate priority_queue. In particular, vector (23.3.6) and dequeue (23.3.3) can be used. Instantiating priority_queue also involves supplying a function or function object for making priority comparisons; the library assumes that the function or function object defines a strict weak ordering (25.4).

```
namespace std {
    template <class T, class Container = vector<T>,
        class Compare = less<typename Container::value_type> >
    class priority_queue {
    public:
        typedef typename Container::value_type      value_type;
        typedef typename Container::reference       reference;
        typedef typename Container::const_reference const_reference;
        typedef typename Container::size_type       size_type;
        typedef          Container                  container_type;
    protected:
        Container c;
        Compare comp;
    public:
        priority_queue(const Compare& x, const Container&);
        explicit priority_queue(const Compare& x = Compare(), Container&& = Container());
        template <class InputIterator>
          priority_queue(InputIterator first, InputIterator last,
                         const Compare& x, const Container&);
        template <class InputIterator>
          priority_queue(InputIterator first, InputIterator last,
                         const Compare& x = Compare(), Container&& = Container());
        template <class Alloc> explicit priority_queue(const Alloc&);
        template <class Alloc> priority_queue(const Compare&, const Alloc&);
        template <class Alloc> priority_queue(const Compare&,
                                              const Container&, const Alloc&);
        template <class Alloc> priority_queue(const Container&, const Alloc&);
        template <class Alloc> priority_queue(
            const Compare&, const Container&, const Alloc&);
        template <class Alloc> priority_queue(priority_queue&&, const Alloc&);
        template <class Alloc> priority_queue(const priority_queue&, const Alloc&);

        bool       empty() const            { return c.empty(); }
        size_type  size() const             { return c.size(); }
        const_reference top() const         { return c.front(); }
        void push(const value_type& x);
        void push(value_type&& x);
        template <class... Args> void emplace(Args&&... args);
};
```