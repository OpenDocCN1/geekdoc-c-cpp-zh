Given that, we can write

```
void f3(int n)
{
    int* p = new int[n];    //allocate n ints
    vector v(n);            // define a vector (which allocates another n ints)
    // ... use p and v ...
    delete[] p;             // deallocate the ints
} // vector automatically cleans up after v
```

Suddenly, that delete[] looks rather tedious and error-prone! Given vector, there is no reason to allocate memory using new just to deallocate it using delete[] at the end of a function. That's what vector does and does better. In particular, a vector cannot forget to call its destructor to deallocate the memory used for the elements.

We are not going to go into great detail about the uses of destructors here, but they are great for handling resources that we need to first acquire (from somewhere) and later give back: files, threads, locks, etc. Remember how iostreams clean up after themselves? They flush buffers, close files, free buffer space, etc. That's done by their destructors. Every class that “owns” a resource needs a destructor.

# 17.5.1 Generated destructors

If a member of a class has a destructor, then that destructor will be called when the object containing the member is destroyed. For example:

```
struct Customer {
    string name;
    vector<string> addresses;
    // ...
};

void some_fct()
{
    Customer fred;    // initialize fred
    // use fred
}
```

When we exit some_fct(), so that fred goes out of scope, fred is destroyed; that is, the destructors for name and addresses are called. This is obviously necessary for destructors to be useful and is sometimes expressed as “The compiler generated a destructor for Customer, which calls the members’ destructors.” That is