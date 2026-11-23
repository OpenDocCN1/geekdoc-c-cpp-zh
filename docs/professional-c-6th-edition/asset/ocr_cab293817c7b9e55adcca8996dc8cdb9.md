```
template <typename E>
Grid(const Grid<E>& src);

template <typename E>
Grid operator-(const Grid<E>& rhs);

void swap(Grid& other) noexcept;

};
// Omitted for brevity
```

The original copy constructor and copy assignment operator cannot be removed. The compiler will not call these new parametrized copy constructor and parametrized copy assignment operator if E equals T.

Examine the new parametrized copy constructor first:

```
template <typename E>
Grid(const Grid<E>& src);
```

You can see that there is another template header with a different typename, E (short for "element"). The class is parametrized on one type, T, and the new copy constructor is additionally parametrized on a different type, E. This twofold parametrization allows you to copy grids of one type to another.

Here is the definition of the new copy constructor:

```
template <typename T>
template <typename E>
Grid<T>::Grid(const Grid<E>& src)
    : Grid( src.getWidth(), src.getHeight() )
{
    // The ctor-initializer of this constructor delegates first to the
    // no-copy constructor to allocate the proper amount of memory.

    // The next step is to copy the data.
    for (std::size_t i { 0 }; i < m_width; ++i) {
        for (std::size_t j { 0 }; j < m_height; ++j) {
            at(i, j) = src.at(i, j);
        }
    }
}
```

As you can see, you must declare the class template header (with the T parameter) before the member template header (with the E parameter). You can't combine them like this:

```
template <typename T, typename E>
Grid<T>::Grid(const Grid<E>& src) // Wrong for nested template constructor!
```

In addition to the extra template header before the constructor definition, note that you must use the public accessor member functions getWidth(), getHeight(), and at() to access the elements of src. That's because the object you're copying to is of type Grid<T>, and the object you're copying from is of type Grid<E>. They are not the same type, so you must use public member functions.

The swap() member function is straightforward:

```
template <typename T>
void Grid<T>::swap(Grid& other) noexcept
{
```