
push_heap(c.begin(), c.end(), comp);

```
void pop();
```

- 4. Effects: As if by:

```
pop_heap(c.begin(), c.end(), comp);
```

```
c.pop_back();
```

## 26.6.5.4 priority_queue specialized algorithms [priqueue.special]

```
template<class T, class Container, class Compare>
void swap(priority_queue<T, Container, Compare>& x,
          priority_queue<T, Container, Compare>& y) noexcept(noexcept(x.swap(y)));
```

- 1. Remarks: This function shall not participate in overload resolution unless is_swappable_v<Container> is true and is_swappable_v<Compare> is true.

- 2. Effects: As if by x.swap(y).

## 26.6.6 Class template stack [stack]

- 1. Any sequence container supporting operations back(), push_back() and pop_back() can be used to instantiate stack. In particular, vector (26.3.11), list (26.3.10) and deque (26.3.8) can be used.

### 26.6.6.1 stack definition [stack.defn]

```
namespace std {
template <class T, class Container = deque<T>>
class stack {
public:
    using value_type = typename Container::value_type;
    using reference = typename Container::reference;
    using const_reference = typename Container::const_reference;
    using size_type = typename Container::size_type;
    using container_type = Container;

protected:
    Container c;

public:
    explicit stack(const Container&);
    explicit stack(Container&& = Container());
    template <class Alloc> explicit stack(const Alloc&);
    template <class Alloc> stack(const Container&, const Alloc&);
    template <class Alloc> stack(Container&&, const Alloc&);
    template <class Alloc> stack(const stack&, const Alloc&);
    template <class Alloc> stack(stack&&, const Alloc&);

    bool empty() const { return c.empty(); }
    size_type size() const { return c.size(); }
    reference top() { return c.back(); }
    const_reference top() const { return c.back(); }
    void push(const value_type& x) { c.push_back(x); }
    void push(value_type&& x) { c.push_back(std::move(x)); }
    template <class... Args>
    reference emplace(Args&&... args) { return c.emplace_back(std::forward<Args>(args)...); }
    void pop() { c.pop_back(); }
}
```

```
void swap(stack& s) noexcept(is_nothrow_swappable_v<Container>)
{ using std::swap; swap(c, s.c); }
}

template<class Container>
stack(Container) -> stack<typename Container::value_type, Container>;

template<class Container, class Allocator>
stack(Container, Allocator) -> stack<typename Container::value_type, Container>;

template <class T, class Container>
bool operator==(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator!=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator<(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator>(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator<=(const stack<T, Container>& x, const stack<T, Container>& y);
template <class T, class Container>
bool operator>=(const stack<T, Container>& x, const stack<T, Container>& y);

void swap(stack<T, Container>& x, stack<T, Container>& y) noexcept(noexcept(x.swap(y)));

template <class T, class Container, class Alloc>
struct uses_allocator<stack<T, Container>, Alloc>
: uses_allocator<Container, Alloc>::type { };
```

### 26.6.6.2 stack constructors

- 1. explicit stack(const Container& cont);
   Effects: Initializes c with cont.

- 2. explicit stack(Container&& cont = Container());
   Effects: Initializes c with std::move(cont).

### 26.6.6.3 stack constructors with allocators

If uses_allocator_v<container_type, Alloc> is false the constructors in this subclause shall not participate in overload resolution.

- 1. template <class Alloc> explicit stack(const Alloc& a);
   Effects: Initializes c with a.

- 2. template <class Alloc> stack(container_type& cont, const Alloc& a);
   Effects: Initializes c with cont as the first argument and a as the second argument.

- 3. template <class Alloc> stack(container_type&& cont, const Alloc& a);
   Effects: Initializes c with cont as the first argument and a as the second argument.

- 4. template <class Alloc> stack(const stack& s, const Alloc& a);
   Effects: Initializes c with s.c as the first argument and a as the second argument.

- 6. template <class Alloc> stack(stack&& s, const Alloc& a);
   Effects: Initializes c with std::move(s.c) as the first argument and a as the second argument.

### 26.6.6.4 stack operators [stack.ops]

- 1. `template <class T, class Container>
   bool operator==(const stack<T, Container>& x, const stack<T, Container>& y);`
   Returns: x.c == y.c.

- 2. `template <class T, class Container>
   bool operator!=(const stack<T, Container>& x, const stack<T, Container>& y);`
   Returns: x.c != y.c.

- 3. `template <class T, class Container>
   bool operator<(const stack<T, Container>& x, const stack<T, Container>& y);`
   Returns: x.c < y.c.

- 4. `template <class T, class Container>
   bool operator<=(const stack<T, Container>& x, const stack<T, Container>& y);`
   Returns: x.c <= y.c.

- 5. `template <class T, class Container>
   bool operator>(const stack<T, Container>& x, const stack<T, Container>& y);`
   Returns: x.c > y.c.

- 6. `template <class T, class Container>
   bool operator>=(const stack<T, Container>& x, const stack<T, Container>& y);`
   Returns: x.c >= y.c.

### 26.6.6.5 stack specialized algorithms [stack.special]

```
template <class T, class Container>
void swap(stack<T, Container>& x, stack<T, Container>& y) noexcept(noexcept(x.swap(y)));
```

- 1. Remarks: This function shall not participate in overload resolution unless is_swappable_v<Container> is true.
- 2. Effects: As if by x.swap(y).

## 27 Iterators library [iterators]

### 27.1 General [iterators.general]

1 This Clause describes components that C++ programs may use to perform iterations over containers (Clause 26), streams (30.7), and stream buffers (30.6).

2 The following subclauses describe iterator requirements, and components for iterator primitives, predefined iterators, and stream iterators, as summarized in Table 92.

Table 92 — Iterators library summary

| Subclause | Header(s) |
|---|---|
| 27.2 Requirements | |
| 27.4 Iterator primitives | <iterator> |
| 27.5 Predefined iterators | |
| 27.6 Stream iterators | |

### 27.2 Iterator requirements [iterator.requirements]

### 27.2.1 In general [iterator.requirements.general]

1 Iterators are a generalization of pointers that allow a C++ program to work with different data structures (containers) in a uniform manner. To be able to construct template algorithms that work correctly and efficiently on different types of data structures, the library formalizes not just the interfaces but also the semantics and complexity assumptions of iterators. An input iterator i supports the expression *i, resulting in a value of some object type T, called the value type of the iterator. An output iterator i has a non-empty set of types that are writable to the iterator; for each such type T, the expression *i = o is valid where o is a value of type T. An iterator i for which the expression (*i).m is well-defined supports the expression i->m with the same semantics as (*i).m. For every iterator type X for which equality is defined, there is a corresponding signed integer type called the difference type of the iterator.

2 Since iterators are an abstraction of pointers, their semantics is a generalization of most of the semantics of pointers in C++. This ensures that every function template that takes iterators works as well with regular pointers. This document defines five categories of iterators, according to the operations defined on them: input iterators, output iterators, forward iterators, bidirectional iterators and random access iterators, as shown in Table 93.

Table 93 — Relations among iterator categories

| Random Access | Bidirectional | Forward | Input |
|---|---|---|---|
| | | | Output |

3 Forward iterators satisfy all the requirements of input iterators and can be used whenever an input iterator is specified; Bidirectional iterators also satisfy all the requirements of forward iterators and can be used whenever a forward iterator is specified; Random access iterators also satisfy all the requirements of bidirectional iterators and can be used whenever a bidirectional iterator is specified.

4 Iterators that further satisfy the requirements of output iterators are called mutable iterators. Nonmutable iterators are referred to as constant iterators.
