```
```cpp
void print(const vector<double>& v)  // pass-by-const-reference
{
    // ...
    v[1] = 7;   // error: v is a const (is not mutable)
    // ...
}
```
```

Pass-by-const-reference is a useful and popular mechanism. Consider again the my_find() function (§8.5.1) that searches for a string in a vector of strings. Pass-by-value could be unnecessarily costly:

```
```cpp
int my_find(vector<string>& vs, string s);  // pass-by-value: copy
```
```

If the vector contained thousands of strings, you might notice the time spent even on a fast computer. So, we could improve my_find() by making it take its arguments by const reference:

```
```cpp
// pass-by-const-reference: no copy, read-only access
int my_find(const vector<string>& vs, const string& s);
```
```

# ## 8.5.5 Pass-by-reference

But what if we did want a function to modify its arguments? Sometimes, that's a perfectly reasonable thing to wish for. For example, we might want an init() function that assigned values to vector elements:

```
```cpp
void init(vector<double>& v)  // pass-by-reference
{
    for (int i = 0; i<v.size(); ++i) v[i] = i;
}
```
```

```
```cpp
void g(int x)
{
    vector<double>& vd1(10);     // small vector
    vector<double>& vd2(1000000); // large vector
    vector<double>& vd3(x);      // vector of some unknown size

    init(vd1);
    init(vd2);
    init(vd3);
}
```
```