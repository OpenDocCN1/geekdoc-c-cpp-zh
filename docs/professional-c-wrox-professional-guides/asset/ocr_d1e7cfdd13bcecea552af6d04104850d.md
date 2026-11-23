The following example demonstrates how to use `std::function` to implement a function pointer.
It creates a function pointer `f1` to point to the function `func()`. Once `f1` is defined, you can call
`func()` by using the name `func` or `f1`:

```
void func(int num, const string& str)
{
    cout << "func( " << num << ", " << str << " )" << endl;
}
int main()
{
    function<void(int, const string&)> f1 = func;
    f1(1, "test");
    return 0;
}
```

Of course, in the preceding example it is possible to use the C++11 `auto` keyword, which removes
the need for you to specify the exact type of `f1`. The following works exactly the same and is much
shorter:

```
auto f1 = func;
```

Since `std::function` types behave as function pointers, they can be passed to STL algorithms as
shown in the following example using the `count_if()` algorithm. STL algorithms are discussed in
Chapter 13.

```
bool isEven(int num)
{
    return num % 2 == 0;
}
int main()
{
    vector<int> vec;
    for (int i = 0; i < 10; ++i)
        vec.push_back(i);
    auto f2 = isEven; // f2 will be of type function<bool(int)>
    int count = count_if(vec.cbegin(), vec.cend(), f2);
    cout << "count = " << "even numbers" << endl;
    return 0;
}
```

After the preceding examples, you might think that `std::function` is not really useful, but where
`std::function` really shines, is accepting a function pointer as argument to your own function.
The following example defines a function called `process()`, which accepts a reference to a `vector`