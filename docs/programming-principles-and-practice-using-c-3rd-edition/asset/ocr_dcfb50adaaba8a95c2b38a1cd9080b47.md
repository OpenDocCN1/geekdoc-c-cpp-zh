We have successfully moved 3 doubles out of fill() and into its caller at the cost of 4 single-word assignments. The cost would be the same had we moved 100,000 doubles out of fill().

In a simple case like this, a compiler can figure out how to do even better, and some have done so for decades. It simply constructs res in vec’s location. That way, there never is a separate res to copy. This is called copy elision. However, to avoid copying in every case, we need to express such a move in C++ code. How? We define move operations to complement the copy operations:

```
class Vector {
    int sz;
    double* elem;
public:
    Vector(Vector& arg);        // move constructor
    Vector& operator=(Vector& arg); // move assignment
    // ...
};
```

AA The funny && notation is called an rvalue reference. We use it for defining move operations. Note that move operations do not take const arguments; that is, we write (Vector&) and not (const Vector&). Part of the purpose of a move operation is to modify the source, to make it “empty.” The definitions of move operations tend to be simple. They tend to be simpler and more efficient than their copy equivalents. For Vector, we get

```
Vector::Vector(Vector& arg)     // copy arg’s elem and sz
    :sz{arg.sz}, elem{arg.elem}
{
    arg.sz = 0;         // make arg the empty Vector
    arg.elem = nullptr;
}
```

```
Vector& Vector::operator=(Vector& arg)    // move arg to this Vector
{
    if (this != &arg) {     // protect against self-assignment (e.g., v=v)
        delete[] elem;      // deallocate old space
        elem = arg.elem;    // copy arg’s elem and sz
        sz = arg.sz;
        arg.elem = nullptr; // make arg the empty Vector
        arg.sz = 0;
    }
    return *this;           // return a self-reference (§15.8)
}
```

By defining a move constructor, we make it easy and cheap to move around large amounts of information, such a vector with many elements. Consider again:

```
Vector fill(istream& is)
{
    Vector res;             // assuming we have a default constructor (§17.5)
```