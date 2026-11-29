Subscripting with integers is defined like this:

```
    template<typename T, size_t N>          // subscripting with integers
        template<typename... Args>
        Enable_if<Matrix_impl::Requesting_element<Args...>,T>&
    Matrix<T,N>::operator()(Args... args)
    {
        assert(Matrix_impl::check_bounds(desc, args...));
        return *(data() + desc(args...));
    }
```

The `check_bounds()` predicate checks that the number of subscripts equals the number of dimensions and that the subscripts are within bounds:

```
    template<size_t N, typename... Dims>
    bool check_bounds(const Matrix_slice<N>& slice, Dims... dims)
    {
        size_t indexes[N] {size_t(dims)...};
        return equal(indexes, indexes+N, slice.extents, less<size_t> {});
    }
```

The actual location of the element in the `Matrix` is calculated by invoking the `Matrix`'s `Matrix_slice`'s generalized slice calculation presented as a function object: `desc(args...)`. Add to that the start of the data (`data()`) and we have our location:

```
        return *(data() + desc(args...));
```

This leaves the most mysterious part of the declaration for last. The specification of `operator()`'s return type looks like this:

```
    Enable_if<Matrix_impl::Requesting_element<Args...>,T>&
```

So the return type is `T&` provided that

```
        Matrix_impl::Requesting_element<Args...>()
```

is true (§28.4). This predicate simply checks that every subscript can be converted to the required `size_t` by using a concept version of the standard-library predicate `is_convertible` (§35.4.1):

```
    template<typename... Args>
    constexpr bool Requesting_element()
    {
        return All(Convertible<Args,size_t>...);
    }
```

`All()` simply applies its predicate to every element of a variadic template:

```
        constexpr bool All() { return true; }

    template<typename... Args>
    constexpr bool All(bool b, Args... args)
    {
        return b && All(args...);
    }
```