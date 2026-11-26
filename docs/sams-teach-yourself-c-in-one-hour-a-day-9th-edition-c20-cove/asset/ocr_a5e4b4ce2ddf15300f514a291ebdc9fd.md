# Lesson 22. Lambda Expressions

Lambda expressions, which were introduced in C++11 and have been improved in more recent versions of C++, define function objects without requiring a class or a struct with a name. Recent amendments in C++20 add support for template arguments.

In this lesson, you find out

+   - How to program a lambda expression
+   - How to use lambda expressions as predicates
+   - What generic lambda expressions are
+   - How to program lambda expressions that can hold and manipulate state

# What Is a Lambda Expression?

A lambda expression can be visualized as a compact version of an unnamed struct (or class) with a public `operator()` function. In that sense, a lambda expression is a function object. Before we get into programming lambda functions, let’s revisit a function object from Listing 21.1 (from Lesson 21, “Understanding Function Objects”) as an example:

```
// struct that behaves as a unary function
template <typename elementType>
struct DisplayElement
{
    void operator()(const elementType& element) const
    {
        cout << element << ' ';
    }
};
```

This function object displays the element on the screen by using `cout`. It would be used in algorithms such as `std::for_each()`, as shown in this example:

```
// Display every integer contained in a vector
for_each(numsInVec.cbegin(), // Start of range
         numsInVec.cend(),   // End of range
         DisplayElement<int>()); // Unary function object
```

A lambda equivalent of `struct DisplayElement` requires a single line of code:

```
auto lambda = [](const int& element) (cout << element << ' '; );
```

This is what it looks like when used with `for_each()`: