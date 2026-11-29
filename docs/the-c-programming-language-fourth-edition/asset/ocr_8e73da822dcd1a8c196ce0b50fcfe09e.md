are separated by a fixed number of elements (a stride). A Matrix_slice is a function object, and its operator() does a stride calculation (§40.5.6):

842

# A Matrix Design

# Chapter 29

```
template<size_t N>
template<typename... Dims>
size_t Matrix_slice<N>::operator()(Dims... dims) const
{
static_assert(sizeof...(Dims) == N, "");
size_t args[N] { size_t(dims)... };
// Copy arguments into an array
return inner_product(args,args+N,strides.begin(),siz e_t(0));
}
```

Subscripting must be efficient. This is a simplified algorithm that needs to be optimized. If nothing else, specialization can be used to eliminate the simplifying copy of subscripts out of the variadic template's parameter pack. For example:

```
template<>
struct Matrix_slice<1> {
// ...
size_t operator()(siz e_t i) const
```