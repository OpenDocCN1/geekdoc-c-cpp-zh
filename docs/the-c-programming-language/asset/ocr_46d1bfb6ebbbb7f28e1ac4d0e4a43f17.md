```
```cpp
template<size_t N, typename I, typename List>
Enable_if<(N>1),void> add_extents(I& first, const List& list)
{
    assert(check_non_jagged(list));
    first = list.size();
    add_extents<N-1>(++first, list.begin());
}
```
```

```
```cpp
template<size_t N, typename I, typename List>
Enable_if<(N==1),void> add_extents(I& first, const List& list)
{
    first++ = list.size();    // we reached the deepest nesting
}
```
```

The check_non_jagged() function checks that all rows have the same number of elements:

```
```cpp
template<typename List>
bool check_non_jagged(const List& list)
{
    auto i = list.begin();
    for (auto j = i+1; j!=list.end(); ++j)
        if (i->size()!=j->size())
            return false;
    return true;
}
```
```

We need insert_flat() to take a possibly nested initializer list and present its elements to Matrix<T> as a vector<T>. It takes the initializer_list given to a Matrix as the Matrix_initializer and provides the elements as the target:

```
```cpp
template<typename T, typename Vec>
void insert_flat(initializer_list<T> lst, Vec& vec)
{
    add_list(lst.begin(),lst.end(),vec);
}
```
```

Unfortunately, we can't rely on the elements being allocated contiguously in memory, so we need to build the vector through a set of recursive calls. If we have a list of initializer lists, we recurse through each:

```
```cpp
template<typename T, typename Vec>    // nested initializer_lists
void add_list(const initializer_list<T>* first, const initializer_list<T>* last, Vec& vec)
{
    for (;first!=last;++first)
        add_list(first->begin(),first->end(),vec);
}
```
```

When we reach a list with non-initializer_list elements, we insert those elements into our vector: