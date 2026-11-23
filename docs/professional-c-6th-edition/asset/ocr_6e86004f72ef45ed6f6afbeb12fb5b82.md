# The auto* Syntax

The auto keyword can also be used for pointers. Here's an example:

```
int i { 123 };
auto p { &i };
```

The type of p is int*. There is no danger here to accidentally make a copy, unlike when working with references as discussed in the previous section. However, when working with pointers, I do recommend using the auto* syntax as it more clearly states that pointers are involved, for example:

```
auto* p { &i };
```

Additionally, using auto* versus just auto does resolve a strange behavior when using auto, const, and pointers together. Suppose you write the following:

```
const auto p1 { &i };
```

Most of the time, this is not doing what you expect it to do!

Often, when you use const, you want to protect the thing to which the pointer is pointing to. You would think that p1 is of type const int*, but in fact, the type is int* const, so it's a const pointer to a non-const integer! Putting the const after the auto as follows doesn't help; the type is still int* const:

```
auto const p2 { &i };
```

When you use auto* in combination with const, then it is behaving as you would expect. Here's an example:

```
const auto* p3 { &i };
```

Now p3 is of type const int*. If you really want a const pointer instead of a const integer, you put the const at the end:

```
auto* const p4 { &i };
```

p4 has type int* const.

Finally, with this syntax you can make both the pointer and the integer constant:

```
const auto* const p5 { &i };
```

p5 is of type const int* const. You cannot achieve this if you omit the *.

# Copy List vs. Direct List Initialization

There are two types of initializations that use braced initializer lists:

+   > Copy list initialization: `T obj = {arg1, arg2, ...};`
+   > Direct list initialization: `T obj {arg1, arg2, ...};`

In combination with auto type deduction, there is an important difference between copy- and direct list initialization. Here is an example:

```
// Copy list initialization
auto a = { 11 }; // initializer_list<int>
auto b = { 11, 22 }; // initializer_list<int>
```