Pass-by-const-reference is a useful and popular mechanism. Consider again the my_find() function (§7.4.1) that searches for a string in a vector of strings. Pass-by-value could be unnecessarily costly:

```
int my_find(vector<string>& vs, string s); // pass-by-value: copy
```

If the vector contained many thousands of strings, you might notice the time spent even on a fast computer. So, we could improve my_find() by making it take its arguments by const reference:

```
int my_find(const vector<string>& vs, const string& s); // pass-by-const-reference: no copy, read-only
```

# 7.4.5 Pass-by-reference

But what if we did want to modify its arguments? Sometimes, that's a perfectly reasonable thing to wish for. For example, we might want an init() function that assigns values to vector elements:

```
void init(vector<double>& v)     // pass-by-reference
{
    for (int i = 0; i<v.size(); ++i)
        v[i] = i;
}
```

```
void g(int x)
{
    vector<double> vd1(10);      // small vector
    vector<double> vd2(1000000); // large vector
    vector<double> vd3(x);       // vector of some unknown size

    init(vd1);
    init(vd2);
    init(vd3);
}
```

Here, we wanted init() to modify the argument vector, so we did not copy (did not use pass-by-value) or declare the reference const (did not use pass-by-const-reference) but simply passed a “plain reference” to the vector.

Let us consider references from a more technical point of view. A reference is a construct that allows us to declare a new name for an object. For example, int& is a reference to an int, so we can write

```
int x = 7;
int& r = x;
```

Or graphically:

![](bbox=[0.3, 0.82, 0.65, 0.88])