The first rule, “prefer the default constructor,” is basically common sense: pick the simplest constructor when you can. Furthermore, if you define an initializer-list constructor to do something with an empty list that differs from what the default constructor does, you probably have a design error on your hands.

The second rule, “prefer the initializer-list constructor,” is necessary to avoid different resolutions based on different numbers of elements. Consider std::vector (§31.4):

```
```cpp
vector<int> v1{1};        // one element
vector<int> v2{1,2};      // two elements
vector<int> v3{1,2,3};    // three elements
```
```

```
```cpp
vector<string> vs1 {"one"};
vector<string> vs2 {"one", "two"};
vector<string> vs3 {"one", "two", "three"};
```
```

In every case, the initializer-list constructor is used. If we really want to invoke the constructor taking one or two integer arguments, we must use the () notation:

```
```cpp
vector<int> v1{1};        // one element with the default value 0
vector<int> v2(1,2);      // one element with the value 2
```
```

# 17.3.4.2 Use of initializer_lists

A function with an initializer_list<T> argument can access it as a sequence using the member functions begin(), end(), and size(). For example:

```
```cpp
void f(initializer_list<int> args)
{
    for (int i = 0; i<args.size(); ++i)
        cout << args.begin()[i] << "\n";
}
```
```

Unfortunately, initializer_list doesn’t provide subscripting.

An initializer_list<T> is passed by value. That is required by the overload resolution rules (§12.3) and does not impose overhead because an initializer_list<T> object is just a small handle (typically two words) to an array of Ts.

That loop could equivalently have been written:

```
```cpp
void f(initializer_list<int> args)
{
    for (auto p=args.begin(); p!=args.end(); ++p)
        cout << *p << "\n";
}
```
```

or:

```
```cpp
void f(initializer_list<int> args)
{
    for (auto x : args)
        cout << x << "\n";
}
```
```