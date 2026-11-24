```
// Add({.y = 4}, 3);
}
```

Here Point is a before with the three members y, x, z. The two functions, Add [A], are for either Point or a new aggregate Point2D. The latter one uses a capital X [A]. If we now use the three different ways to call Add as shown in [B] and [C], they do work because of X and x. This helps the compiler to resolve to which type we refer. Without that, the overloads are ambiguous, as [C] illustrates. With just .y, which is fine as a designated initializer, the compiler finds Point as well as Point2D as a possible type to create when calling Add. This is an ambiguity the compiler cannot resolve. Simplified, if we are able to distinguish which type is meant by looking at the initialization, the compiler is as well.

The reason for this behavior here is that during overload resolution, the order of the designators doesn't matter. This is why it does not help us to start with .x=3, .y=4 to tell the compiler that we like a Point2D created.

# 8.3 Direct-initialization for aggregates

C++20 makes initialization a bit more consistent, although it is still a C++ topic that can easily fill books. Since C++11, we have braced initialization for a lot of cases in addition to parentheses. Since then, there is always a debate on which way to use and which is the best. It is a bit unfortunate that the curly braces initialization is also referred to as uniform initialization. The dream at the time was to provide programmers with only one form of initialization that supersedes all the others and is uniformly usable. It turned out to be only a dream.

# 8.3.1 Initialization forms: Braced or parenthesis initialization

Braced initialization has the benefits of preventing narrowing conversions and performing a default or zero initialization. But it also has some drawbacks. Here is a popular one:

+   1. `std::vector<int> v1(35);` [A] Using parentheses
+   2. `std::vector<int> v2(35);` [B] Using curly braces