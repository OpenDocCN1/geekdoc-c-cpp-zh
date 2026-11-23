The algorithms are allowed to make multiple copies of function object predicates and call different ones for different elements. The function call operator needs to be const, thus, you cannot write functors such that they count on any internal state to the object being consistent between calls.

Before C++11, a class defined locally in the scope of a function could not be used as a template argument. C++11 removes this limitation. The following example is perfectly legal in C++11, but was not legal before C++11:

```
bool isNumber(const string& str)
{
    class myIsDigit : public unary_function<char, bool>
    {
    public:
        bool operator()( char c) const { return ::isdigit(c); }
    };
    auto end = str.end();
    auto it = find_if(str.begin(), end, not1(myIsDigit()));
    return (it == end);
}
```

Code snippet from FunctionObjects/WritingFunctionObjectLocal.cpp

As you can see from these examples, C++11 lambda expressions allow you to write more readable and more elegant code. We recommend to use simple lambda expressions instead of function objects, and to use function objects only when they need to do more complicated things.

# ALGORITHM DETAILS

This chapter describes the general categories of algorithms, with examples of each. The Standard Library Reference resource on the website (www.wrox.com) contains a summary of all the algorithms.

There are five types of iterators: input, output, forward, bidirectional, and random-access. These are described in Chapter 12. There is no formal class hierarchy of these iterators, because the implementations for each container are not part of the standard hierarchy. However, one can deduce a hierarchy based on the functionality they are required to provide. Specifically, every random access iterator is also bidirectional, every bidirectional iterator is also forward, and every forward iterator is also input and output. Figure 13-1 shows such hierarchy. Dotted lines are used because the figure is not a real class hierarchy.

![](bbox=[0.74, 0.7, 0.93, 0.885])