The reason is that our vector::operator[](int) could potentially change a vector. It doesn’t, but the compiler doesn’t know that because we “forgot” to tell it. The solution is to provide a version that is a const member function (see §9.7.4). That’s easily done:

```
class vector {
    // ...
    double& operator[](int n); // for non-const vectors
    double operator[](int n) const; // for const vectors
};
```

We obviously couldn’t return a double& from the const version, so we returned a double value. We could equally well have returned a const double&, but since a double is a small object there would be no point in returning a reference (§8.5.6), so we decided to pass it back by value. We can now write

```
void f(const vector& cv, vector& v)
{
    double d = cv[1]; // fine (uses the const [])
    cv[1] = 2.0; // error (uses the const [])
    double d = v[1]; // fine (uses the non-const [])
    v[1] = 2.0; // fine (uses the non-const [])
}
```

Since vectors are often passed by const reference, this const version of operator[]() is an essential addition.

# 18.6 Arrays

For a while, we have used array to refer to a sequence of objects allocated on the free store. We can also allocate arrays elsewhere as named variables. In fact, they are common

+   - As global variables (but global variables are most often a bad idea)
+   - As local variables (but arrays have serious limitations there)
+   - As function arguments (but an array doesn’t know its own size)
+   - As class members (but member arrays can be hard to initialize)

Now, you might have detected that we have a not-so-subtle bias in favor of vectors over arrays. Use std::vector where you have a choice – and you have a choice in most contexts. However, arrays existed long before vectors and are roughly equivalent to what is offered in other languages (notably C), so you must know