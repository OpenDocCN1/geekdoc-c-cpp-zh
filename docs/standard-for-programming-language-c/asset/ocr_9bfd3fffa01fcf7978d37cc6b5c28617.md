```
const Container& y);
template <class InputIterator>
priority_queue(InputIterator first, InputIterator last,
const Compare& x = Compare(),
Container&& y = Container()));
```

+   3 Requires: x shall define a strict weak ordering (25.7).

+   4 Effects: Initializes comp with x and c with y (copy constructing or move constructing as appropriate); calls c.insert(c.end(), first, last); and finally calls make_heap(c.begin(), c.end(), comp).

# 23.6.5.2 priority_queue constructors with allocators [priqueue.cons.alloc]

+   1 If uses_allocator_v<container_type, Alloc> is false the constructors in this subclause shall not participate in overload resolution.

```
template <class Alloc> explicit priority_queue(const Alloc& a);
```

+   2 Effects: Initializes c with a and value-initializes comp.

```
template <class Alloc> priority_queue(const Compare& compare, const Alloc& a);
```

+   3 Effects: Initializes c with a and initializes comp with compare.

```
template <class Alloc> priority_queue(const Compare& compare, const Container& cont, const Alloc& a);
```

+   4 Effects: Initializes c with cont as the first argument and a as the second argument, and initializes comp with compare; calls make_heap(c.begin(), c.end(), comp).

```
template <class Alloc> priority_queue(const Compare& compare, Container&& cont, const Alloc& a);
```

+   5 Effects: Initializes c with std::move(cont) as the first argument and a as the second argument, and initializes comp with compare; calls make_heap(c.begin(), c.end(), comp).

```
template <class Alloc> priority_queue(const priority_queue& q, const Alloc& a);
```

+   6 Effects: Initializes c with q.c as the first argument and a as the second argument, and initializes comp with q.comp.

```
template <class Alloc> priority_queue(priority_queue&& q, const Alloc& a);
```

+   7 Effects: Initializes c with std::move(q.c) as the first argument and a as the second argument, and initializes comp with std::move(q.comp).

# 23.6.5.3 priority_queue members [priqueue.members]

```
void push(const value_type& x);
```

+   1 Effects: As if by:
+   c.push_back(x);
+   push_heap(c.begin(), c.end(), comp);

```
void push(value_type&& x);
```

+   2 Effects: As if by:
+   c.push_back(std::move(x));
+   push_heap(c.begin(), c.end(), comp);

```
template <class... Args> void emplace(Args&&... args)
```