Of course, this only works when the parameters to deduce are last in the list of parameters. Suppose the function template is defined as follows:

```
template<typename T1, typename RetType, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```

You have to specify RetType, because the compiler cannot deduce that type. However, because RetType is the second parameter, you have to explicitly specify T1 as well:

```
auto result = add<int, long long>(1, 2);
```

You can also provide a default value for the return type template parameter so that you can call add() without specifying any types:

```
template<typename RetType = long long, typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```

```
auto result = add(1, 2);
```

# Return Type of Function Templates

Continuing the example of the add() function template, wouldn't it be nice to let the compiler deduce the type of the return value? It would; however, the return type depends on the template type parameters, so how can you do this? For example, take the following templatized function:

```
template<typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```

In this example, RetType should be the type of the expression t1+t2, but you don't know this because you don't know what T1 and T2 are.

As discussed in Chapter 1, since C++14 you can ask the compiler to automatically deduce the function return type. So, you can simply write add() as follows:

```
template<typename T1, typename T2>
auto add(const T1& t1, const T2& t2)
{
    return t1 + t2;
}
```

However, using auto to deduce the type of an expression strips away reference and const qualifiers; decltype does not strip them. Before continuing with the add() function template, let's look at the differences between auto and decltype using a non-template example. Suppose you have the following function:

```
const std::string message = "Test";
```

```
const std::string& getString()
{
    return message;
}
```