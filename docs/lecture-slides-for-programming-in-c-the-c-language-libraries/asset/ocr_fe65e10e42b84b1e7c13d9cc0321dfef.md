```
// list node class
struct list_hook {
// ...
list_hook* next_; // pointer to next node in list
list_hook* prev_; // pointer to previous node in list
};

// list traits class (no data members)
template <class T, list_hook<T> T::* P> class list_traits {
// functions for mapping between object and node pointers
};

// list iterator class (C determines if const_iterator)
template <class T, list_hook<T> T::* P, bool C> class list_iterator :
list_traits<T, P>{
// ...
list_hook* node_; // pointer to node of referenced element
};

// list
template <class T, list_hook<T> T::* P> class list :
list_traits<T, P> {
// ...
list_hook node_; // sentinel node
std::size_t size_; // number of elements in list
};
```