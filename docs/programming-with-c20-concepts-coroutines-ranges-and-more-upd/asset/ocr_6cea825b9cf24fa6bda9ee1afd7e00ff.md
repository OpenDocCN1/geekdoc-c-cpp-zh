Great, now that we have our helpers in place, let’s implement Add. Listing 1.4 provides an implementation using C++17.

```
```cpp
template<typename... Args>
std::enable_if_t<are_same_v<Args...>, first_arg_t<Args...>>
Add(const Args&... args) noexcept
{
    return (... + args);
}
```
```

In this implementation, as promised, Add is a variadic function template, which we quickly spot looking at the template head. If we go down two lines, we can see the function’s name, Add, and that it takes the parameter pack as a const &.

The body of Add reveals that I use C++17’s fold expressions (Std-Box 1.2) to apply the plus operation to all the parameter packs elements.

# 1.2 C++17: Fold expressions

Before C++17, whenever we had a parameter pack, we needed to recursively call the function that received the pack and split up the first parameter. That way, we could traverse a parameter pack. C++17 allows us to apply an operation to all elements in the pack. For example, int result = (... + args); applies the + operation to all elements in the pack. Assuming that the pack consists of three objects, this example will produce int result = arg0 + arg1 + arg2;. This is much shorter to write than the recursive version. That one needs to be terminated at some point. With fold expressions, this is done automatically by the compiler. We can use other operations instead of +, like -, /, *, and so on.

The important thing to realize about fold expressions is that it is only a fold expression if the pack expansion has parentheses around it and an operator like +.

So far, I hope that’s all understandable. The part I heavily object to, despite the fact that it is my own code, is the line with the enable_if_t. Yes, it is the state-of-the-art enable_if because, with the _t, we don’t need to say typename in front of it. However, this single line is very hard to read and understand. Depending on your knowledge of C++, it can be easy, but remember the days when you started with C++. There is a lot that one has to learn to understand this single line.

The first part, or argument, is the condition. Here, we pass are_same_v. Should this condition be true, the next parameter which is first_arg_t gets enabled. This then becomes the return type of Add. Right, did you also miss the return type initially?