```
array<string,n> aa = {"John's", "Queens' "};
// error : size not a constant expression
//
}
```

If you need the element count to be variable, use vector. On the other hand, since array's element count is known at compile time, array's size() is a constexpr function.

# 976 Memory and Resources

# Chapter 34

There is no constructor for array that copies an argument value (as there is for vector; §31.3.2).

Instead, a fill() operation is provided:

```
void f()
{
array<int,8> aa;
// uninitialized, so far
aa.fill(99); // assign eight copies of 99
// ...
}
```

Because an array doesn't follow the “handle to elements” model, swap() has to actually swap elements so that swapping two array<T,N>s applies