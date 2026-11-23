+   static (C++23): Marks the function call operator of the lambda closure as static. This can be specified only for stateless lambda expression, i.e., lambda expressions with an empty capture block! Adding this specifier allows the compiler to better optimize the generated code, especially if such stateless lambda expressions are stored inside an std::function or move_only_function wrapper.

+   noexcept specifier: Specifies noexcept clauses for the function call operator of the lambda closure, similar to noexcept exceptions for normal functions.

+   Attributes 1 (C++23): Specifies attributes for the function call operator of the lambda closure, e.g., [[nodiscard]]. Attributes are discussed in Chapter 1.

+   Attributes 2: Specifies attributes for the lambda closure itself.

+   Return type: The type of the returned value. If omitted, the compiler deduces the return type according to the same rules as for function return type deduction; see Chapter 1.

+   Requires clause 1 and 2: Specifies template type constraints for the function call operator of the lambda closure. Chapter 12, "Writing Generic Code with Templates," explains how such constraints can be specified.

> NOTE For lambda expressions that do not capture anything, the compiler automatically provides a conversion operator that converts the lambda expression to a function pointer. Such lambda expressions can then, for example, be used to pass to functions that accept a function pointer as one of their arguments.

# Lambda Expressions as Parameters

Lambda expressions can be passed as arguments to functions in two ways. One option is to have a function parameter of type std::function that matches the signature of the lambda expression. Another option is to use a template type parameter.

For example, a lambda expression can be passed to the findMatches() function from earlier in this chapter:

```
vector values1 { 2, 5, 6, 9, 10, 1, 1 };
vector values2 { 4, 4, 2, 9, 0, 3, 1 };
findMatches(values1, values2,
    [](int value1, int value2) { return value1 == value2; },
    printMatch);
```

# Generic Lambda Expressions

It is possible to use auto type deduction for parameters of lambda expressions instead of explicitly specifying concrete types for them. To specify auto-type deduction for a parameter, the type is simply specified as auto, auto&, or auto*. The type deduction rules are the same as for template argument deduction.