Had the point of instantiation been after f() the call c.sort() would have failed to find the definition of Container<int>.

Relying on template arguments to make dependencies explicit simplifies our thinking about the template code and even allows us to access local information. For example:

```
```cpp
void fff()
{
    struct S ( int a,b; };
    vector<>S > vs;
    // ...
}
```
```

Here, S is a local name, but since we use it as an explicit argument, rather than trying to bury its name in the definition of vector, we have no potentially surprising subtleties.

So why don't we completely avoid nonlocal names in template definitions? That would certainly solve the technical problem with name lookup, but – as for ordinary function and class definitions – we want to be able to use “other functions and types” freely in our code. Turning every dependency into an argument can lead to very messy code. For example:

```
```cpp
template<typename T>
void print_sorted(vector<T>& v)
{
    sort(v.begin(),v.end());
    for (const auto T x : v)
        cout << x << " \n";
}
```
```

```
```cpp
void use(vector<string>& vec)
{
    // ...
    print_sorted(vec); // using std::sort, then using std::cout
}
```
```

Here, we are using just two nonlocal names (sort and cout, both from the standard library). To eliminate those we would need to add parameters:

```
```cpp
template<typename T, typename S>
void print_sorted(vector<T>& v, S sort, ostream& os)
{
    sort(v.begin(),v.end());
    for (const auto T x : v)
        os << x << "\n";
}
```
```

```
```cpp
void fct(vector<string>& vec)
{
    // ...
    using Iter = decltype(vec.begin()); // vec's iterator type
    print_sorted(vec,std::sort<Iter>,std::cout);
}
```
```