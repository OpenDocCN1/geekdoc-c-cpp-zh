```
1 auto v = std::vector<int>{3, 4, 5};
2 const int size = v.size(); // int is the wrong type
```

This example uses `int` to store the size. The code compiles and, in a lot of cases, works. Despite that, the code is incorrect. A `std::vector` does not return `int` in its size function. The size function usually returns `size_t`, but this is not guaranteed. Because of that, there is a `size_type` definition in the vector that tells us the correct type. Especially if your code runs on different targets using different compilers and standard libraries, these little things matter. The correct version of the code is using the `size_type` instead of `int`. To access it, we need to spell out the vector, including its arguments, making the statement long and probably beginner unfriendly.

```
1 auto v = std::vector<int>{3, 4, 5};
2 // Using the correct type
3 const std::vector<int>::size_type size = v.size();
```

The alternative so far was to use `auto`, as shown below, and by that, let the compiler deduce the type and keep the code to write and read short. Now the code is more readable in terms of what it does, but even harder to know what the type is. Most likely, the deduced type is not a floating-point type, but only with a knowledge of the STL, can you say that.

```
1 auto v = std::vector<int>{3, 4, 5};
2 const auto size = v.size(); // Let the compiler deduce the type
```

This is where Concepts can help us use the best of the two worlds. Think about what we usually need to know in these places. It is not necessarily the precise type but the interface that type gives us. We expect, and the following code probably requires, the type to be some sort of integral type. Do you remember the abbreviated function template syntax? There we could prefix an argument with a concept to constrain the parameter's type. We can do the exact same thing for `auto` variables in C++20.