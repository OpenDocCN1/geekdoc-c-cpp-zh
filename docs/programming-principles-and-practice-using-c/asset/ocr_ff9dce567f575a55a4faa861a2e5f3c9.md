costly. We should not be obsessed by cost, but doing unnecessary work can be embarrassing because it is an indication that we didn’t directly express our idea of what we wanted. For example, we could write a function to print out a vector of floating-point numbers like this:

```
void print(vector<double> v) // pass-by-value; appropriate?
{
    cout << "(";
    for (int i= 0; i<v.size(); ++i) {
        cout << v[i];
        if (i<v.size()-1) cout << ", ";
    }
    cout << ")\n";
}
```

We could use this print() for vectors of all sizes. For example:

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

This code works, but the first call of print() has to copy ten doubles (probably 80 bytes), the second call has to copy a million doubles (probably 8 megabytes), and we don’t know how much the third call has to copy. The question we must ask ourselves here is: “Why are we copying anything at all?” We just wanted to print the vectors, not to make copies of their elements. Obviously, there has to be a way for us to pass a variable to a function without copying it. As an analogy, if you weren’t given the task to make a list of books in a library, the librarians wouldn’t ship you a copy of the library building and all its contents; they would send you the address of the library, so that you could go and look at the books. So, we need a way of giving our print() function “the address” of the vector to print() rather than the copy of the vector. Such an “address” is called a reference and is used like this: