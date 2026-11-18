# 27.5.2.5 Class template insert_iterator

```
namespace std {
template <class Container>
class insert_iterator {
protected:
    Container* container;
    typename Container::iterator iter;
public:
    using iterator_category = output_iterator_tag;
    using value_type = void;
    using difference_type = void;
    using pointer = void;
    using reference = void;
    using container_type = Container;

    insert_iterator(Container& x, typename Container::iterator i);
    insert_iterator& operator=(const typename Container::value_type& value);
    insert_iterator& operator=(typename Container::value_type&& value);

    insert_iterator& operator*();
    insert_iterator& operator++();
    insert_iterator& operator++(int);
};
template <class Container>
insert_iterator<Container> inserter(Container& x, typename Container::iterator i);
}
```

# 27.5.2.6 insert_iterator operations

# 27.5.2.6.1 insert_iterator constructor

insert_iterator(Container& x, typename Container::iterator i);
1 Effects: Initializes container with addressof(x) and iter with i.

# 27.5.2.6.2 insert_iterator::operator=

insert_iterator& operator=(const typename Container::value_type& value);
1 Effects: As if by:
   iter = container->insert(iter, value);
   ++iter;
2 Returns: *this.

insert_iterator& operator=(typename Container::value_type&& value);
3 Effects: As if by:
   iter = container->insert(iter, std::move(value));
   ++iter;
4 Returns: *this.

# 27.5.2.6.3 insert_iterator::operator*

insert_iterator& operator*();
1 Returns: *this.