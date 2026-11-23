The graph clearly shows that most of the generated random numbers are around the center of the range. In this example, the value 50 is randomly chosen around 40,000 times, while values like 20 and 80 are chosen only around 500 times.

# OPTIONAL

std::optional, defined in <optional>, holds a value of a specific type, or nothing. It can be used for parameters of a function if you want to allow for values to be optional. It is also often used as a return type from a function if the function can either return something or not. This removes the need to return “special” values from functions such as nullptr; end(); -1, EOF, and so on. It also removes the need to write the function returning a Boolean while storing the actual value in a reference output parameter, such as bool getData(T& dataOut).

Here is an example of a function returning an optional:

```
optional<int> getData(bool giveIt)
{
    if (giveIt) {
        return 42;
    }
    return nullptr; // or simply return {};
}
```

You can call this function as follows:

```
auto data1 = getData(true);
auto data2 = getData(false);
```

To determine whether or not an optional has a value, use the has_value() method, or simply use the optional in an if statement:

```
cout << "data1.has_value = " << data1.has_value() << endl;
if (data2) {
    cout << "data2 has a value." << endl;
}
```

If an optional has a value, you can retrieve it with value(), or with the dereferencing operator:

```
cout << "data1.value = " << data1.value() << endl;
cout << "data1.value = " << *data1 << endl;
```

If you call value() on an empty optional, a bad_optional_access exception is thrown.

value_or() can be used to return either the value of an optional, or another value when the optional is empty:

```
cout << "data2.value = " << data2.value_or(0) << endl;
```

Note that you cannot store a reference in an optional, so optional<T&> does not work. Instead, you can use optional<T*>, optional<reference_wrapper<T>>, or optional<reference_wrapper<const T>>. Remember from Chapter 17 that you can use std::ref() or cref() to create an std::reference_wrapper<T> or a reference_wrapper<const T> respectively.