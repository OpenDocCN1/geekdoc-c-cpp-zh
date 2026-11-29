```
template<typename T, int N> 
struct Array_type { 
  using type = T; 
  static const int dim = N; 
  // ... 
};
```

This **Array_type** is not a standard-library function or even a particularly useful function. I just used it as an excuse to show how to write a simple multi-argument, multi-return-value type function. It can be used like this:

```
using Array = Array_type<int,3>; 

Array::type x;    // x is an int 
constexpr int s = Array::dim;    // s is 3
```

Type functions are compile-time functions. That is, they can only take arguments (types and values) that are known at compile time and produce results (types and values) that can be used at compile time.

Most type functions take at least one type argument, but there are useful ones that don’t. For example, here is a type function that returns an integer type of the appropriate number of bytes:

```
template<int N> 
struct Integer { 
  using type = Select<N,N,Error,signed char,short,Error,int,Error,Error,Error,long>; 
}; 

typename Integer<4>::type i4 = 8;     // 4-byte integer 
typename Integer<1>::type i1 = 9;      // 1-byte integer
```

**Select** is defined and explained in §28.3.1.3. It is of course possible to write templates that take values only and produce values only. I don’t consider those type functions. Also, **constexpr** functions (§12.1.6) are usually a better way of expressing compile-time computations on values. I can compute a square root at compile time using templates, but why would I want to when I can express the algorithm more cleanly using **constexpr** functions (§2.2.3, §10.4, §28.3.2)?

So, C++ type functions are mostly templates. They can perform very general computations using types and values. They are the backbone of metaprogramming. For example, we might want to allocate an object on the stack provided that it is small and on the free store otherwise:

```
constexpr int on_stack_max = sizeof(std::string); // Max size of object we want on the stack
```

```
template<typename T> 
struct Obj_holder { 
  using type = typename std::conditional<sizeof(T)<on_stack_max, 
                                   Scoped<T>,    // first alternative 
                                   On_heap<T>    // second alternative 
>::type; 
};
```