# 20.5.1 Container traversal

Using size(), we can traverse one of our vectors from its first element to its last. For example:

```
void print1(const vector<double>& v)
{
    for (int i = 0; i<v.size(); ++i)
        cout << v[i] << '\n';
}
```

This doesn't work for lists because list does not provide subscripting. However, we can traverse a standard library vector and list using the simpler range-for loop (§4.6.1). For example:

```
void print2(const vector<double>& v, const list<double>& lst)
{
    for (double x : v)
        cout << x << '\n';

    for (double x : lst)
        cout << x << '\n';
}
```

This works for both the standard library containers and for “our” vector and list. How? The “trick” is that the range-for-loop is defined in terms of begin() and end() functions returning iterators to the first and one beyond the end of our vector elements. The range-for-loop is simply “syntactic sugar” for a loop over a sequence using iterators. When we defined begin() and end() for our vector and list we “accidentally” provided what the range-for needed.

# 20.5.2 auto

When we have to write out loops over a generic structure, naming the iterators can be a real nuisance. Consider:

```
template<typename T> // requires Element<T>()
void user(vector<T>& v, list<T>& lst)
{
    for (vector<T>::iterator p = v.begin(); p!=v.end(); ++p) cout << *p << '\n';
    list<T>::iterator q = find(lst.begin(), lst.end(), T(42));
}
```