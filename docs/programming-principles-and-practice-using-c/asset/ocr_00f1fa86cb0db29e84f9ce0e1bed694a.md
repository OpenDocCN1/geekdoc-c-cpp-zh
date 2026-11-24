Inevitably, we get to discuss how memory is manipulated when we don't have higher-level types such as **vector** and **string**. We examine arrays and pointers, their relationship, their use, and the traps and pitfalls of their use. This is essential information to anyone who gets to work with low-level uses of C++ or C code.

Please note that the details of **vector** are peculiar to vectors and the C++ ways of building new higher-level types from lower-level ones. However, every “higher-level” type (**string**, **vector**, **list**, **map**, etc.) in every language is somehow built from the same machine primitives and reflects a variety of resolutions to the fundamental problems described here.

# 18.2 Copying

Consider our **vector** as it was at the end of Chapter 17:

```
class vector {
    int sz;             // the size
    double* elem;       // a pointer to the elements
public:
    vector(int s)       // constructor
        :sz(s), elem(new double[s]) { } // allocates memory
    ~vector()           // destructor
        { delete[] elem; }              // deallocates memory
    // ...
};
```

Let's try to copy one of these vectors:

```
void f(int n)
{
    vector v(3);        // define a vector of 3 elements
    v.set(2,2.2);       // set v[2] to 2.2
    vector v2 = v;      // what happens here?
    // ...
}
```

Ideally, v2 becomes a copy of v (that is, = makes copies); that is, v2.size()==v.size() and v2[i]==v[i] for all i’s in the range [0:v.size()). Furthermore, all memory is returned to the free store upon exit from f(). That’s what the standard library **vector** does (of course), but it’s not what happens for our still-too-simple **vector**. Our task is to improve our **vector** to get it to handle such examples correctly, but first let’s figure out what our current version actually does. Exactly