```
using container_type = Container;

explicit back_insert_iterator(Container& x);
back_insert_iterator& operator=(const typename Container::value_type& value);
back_insert_iterator& operator=(typename Container::value_type&& value);

back_insert_iterator& operator*();
back_insert_iterator& operator++();
back_insert_iterator operator++(int);
};
```

# 27.5.2.2 back_insert_iterator operations

# 27.5.2.2.1 back_insert_iterator constructor

```
explicit back_insert_iterator(Container& x);
```

+   1. Effects: Initializes container with addressof(x).

# 27.5.2.2.2 back_insert_iterator::operator=

```
back_insert_iterator& operator=(const typename Container::value_type& value);
```

+   1. Effects: As if by: container->push_back(value);

+   2. Returns: *this.

```
back_insert_iterator& operator=(typename Container::value_type&& value);
```

+   3. Effects: As if by: container->push_back(std::move(value));

+   4. Returns: *this.

# 27.5.2.2.3 back_insert_iterator::operator*

```
back_insert_iterator& operator*();
```

+   1. Returns: *this.

# 27.5.2.2.4 back_insert_iterator::operator++

```
back_insert_iterator& operator++();
back_insert_iterator operator++(int);
```

+   1. Returns: *this.

# 27.5.2.2.5 back_inserter

```
template <class Container>
back_insert_iterator<Container> back_inserter(Container& x);
```

+   1. Returns: back_insert_iterator<Container>(x).

# 27.5.2.3 Class template front_insert_iterator

```
namespace std {
template <class Container>
class front_insert_iterator {
protected:
Container* container;
```