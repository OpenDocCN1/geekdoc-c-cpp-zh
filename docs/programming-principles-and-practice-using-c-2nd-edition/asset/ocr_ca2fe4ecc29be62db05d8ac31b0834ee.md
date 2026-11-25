# ## 8.5.5 Pass-by-reference

But what if we did want a function to modify its arguments? Sometimes, that's a perfectly reasonable thing to wish for. For example, we might want an init() function that assigns values to vector elements:

```
```cpp
void init(vector<double>& v)    // pass-by-reference
{
    for (int i = 0; i<v.size(); ++i) v[i] = i;
}
```
```

```
```cpp
void g(int x)
{
    vector<double> vd1(10);        // small vector
    vector<double> vd2(1000000);   // large vector
    vector<double> vd3(x);         // vector of some unknown size

    init(vd1);
    init(vd2);
    init(vd3);
}
```
```

Here, we wanted init() to modify the argument vector, so we did not copy (did not use pass-by-value) or declare the reference const (did not use pass-by-const-reference) but simply passed a “plain reference” to the vector.

Let us consider references from a more technical point of view. A reference is a construct that allows a user to declare a new name for an object. For example, int& is a reference to an int, so we can write

```
```cpp
int i = 7;

int& r = i;        // r is a reference to i
r = 9;             // i becomes 9
i = 10;
cout << r << ' ' << i << '\n';    // write: 10 10
```
```

![](bbox=[0.64, 0.65, 0.8, 0.69])

That is, any use of r is really a use of i.

References can be useful as shorthand. For example, we might have a

```
```cpp
vector<vector<double> > v;    // vector of vector of double
```
```