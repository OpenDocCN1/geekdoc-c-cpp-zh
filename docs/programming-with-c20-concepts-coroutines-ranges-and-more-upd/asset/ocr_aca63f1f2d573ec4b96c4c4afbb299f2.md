```
<source>:3:8: note: candidate constructor (the implicit default constructor) not viable: requires 0 arguments, but 2 were provided
1 error generated.
Compiler returned: 1
```

It puzzled me many times to recall what I did wrong again. This error is because internally when initializing Point, make_unique uses parentheses to initialize the freshly created object. You can reduce it to the following line of code:

```
const auto* pt = new Point(4, 5);
```

It is just that the rules of C++17 and prior do not allow parentheses for aggregate initialization, and what we have here is an aggregate. The lack of parentheses for an initializer list makes writing a generic perfect forwarding function impossible.

### Generic perfect forwarding

If you desire to write a generic perfect forwarding function pre-C++17, you can use std::is_constructible in a constexpr if. You can use parenthesis in the true branch, and in the false branch, you use curly braces. However, the drawback is that now becomes tough to tell which constructor is invoked, the usual one or the one taking a std::initializer_list.

I saw cases where people falsely concluded from that message that they should provide a constructor for their type. It works, but for the wrong reason. The type with a user-provided constructor is no longer an aggregate.

C++20 supports aggregate initialization from a parenthesized list. It makes the code in Listing 8.21 work without additional adjustments. It does initialize the aggregate nearly like a braced initializer list. Except that narrowing conversions are possible. We can say that what parentheses initialization does remains the same. We just got more places where we can use it. That said, the most vexing parse issue still remains in C++20.

In Listing 8.22 on page 238, you see an overview of the different initialization forms and their results in C++20.