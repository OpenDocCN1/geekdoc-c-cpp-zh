```
int yy = 7;
cout << f(yy) << '\n';    // write: 8
cout << yy << '\n';       // write: 7; f(i) doesn't change yy
}
```

Since a copy is passed, the x=x+1 in f() does not change the values xx and yy passed in the two calls. We can illustrate a pass-by-value argument passing like this:

![](bbox=[0.23, 0.23, 0.72, 0.33])

Pass-by-value is pretty straightforward and its cost is the cost of copying the value.

# 8.5.4 Pass-by-const-reference

Pass-by-value is simple, straightforward, and efficient when we pass small values, such as an int, a double, or a Token (§6.3.2). But what if a value is large, such as an image (often, several million bits), a large table of values (say, thousands of integers), or a long string (say, hundreds of characters)? Then, copying can be costly. We should not be obsessed by cost, but doing unnecessary work can be embarrassing because it is an indication that we didn't directly express our idea of what we wanted. For example, we could write a function to print out a vector of floating-point numbers like this:

```
void print(vector<double> v)    // pass-by-value: appropriate?
{
    cout << "< ";
    for (int i = 0; i<v.size(); ++i) {
        cout << v[i];
        if (i != v.size()-1) cout << ", ";
    }
    cout << " }\n";
}
```

We could use this print() for vectors of all sizes. For example:

```
void f(int x)
{
    vector<double> vd1(10);    // small vector
    vector<double> vd2(1000000); // large vector
}
```