```
void print(const vector<double>& v) // pass-by-const-reference
{
    cout << "{ ";
    or (int i = 0; i<v.size(); ++i) {
        cout << v[i];
        if (i!=v.size()-1) cout << ", ";
    }
    cout << " }\n";
}
```

The & means “reference” and the const is there to stop print() modifying its argument by accident. Apart from the change to the argument declaration, all is the same as before; the only change is that instead of operating on a copy, print() now refers back to the argument through the reference. Note the phrase “refer back”; such arguments are called references because they “refer” to objects defined elsewhere. We can call this print() exactly as before:

```
void f(int x)
{
    vector<double> vd1(10); // small vector
    vector<double> vd2(1000000); // large vector
    vector<double> vd3(x); // vector of some unknown size
    // ... fill vd1, vd2, vd3 with values ...
    print(vd1);
    print(vd2);
    print(vd3);
}
```

We can illustrate that graphically:

![](bbox=[0.28, 0.67, 0.69, 0.82])

A const reference has the useful property that we can’t accidentally modify the object passed. For example, if we made a silly error and tried to assign to an element from within print(), the compiler would catch it: