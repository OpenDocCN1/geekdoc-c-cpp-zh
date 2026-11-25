

```
else if (sz==space)
    reserve(2*space); // if get more space
elem[sz] = d; // add d at end
++sz; // increase the size (sz is the number of elements)
}
```

In other words, if we have no spare space, we double the size of the allocation. In practice that turns out to be a very good choice for the vast majority of uses of vector, and that's the strategy used by most implementations of the standard library vector.

## 19.2.5 Assignment

We could have defined vector assignment in several different ways. For example, we could have decided that assignment was legal only if the two vectors involved had the same number of elements. However, in §18.3.2 we decided that vector assignment should have the most general and arguably the most obvious meaning: after assignment v1=v2, the vector v1 is a copy of v2. Consider:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_708_0.png)

Obviously, we need to copy the elements, but what about the spare space? Do we “copy” the “free space” at the end? We don’t: the new vector will get a copy of the elements, but since we have no idea how that new vector is going to be used, we don’t bother with extra space at the end:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_708_1.png)

The simplest implementation of that is:

- Allocate memory for a copy.
- Copy the elements.
- Delete the old allocation.
- Set the sz, elem, and space to the new values.

Like this:

```
vector& vector::operator=(const vector& a)
    // like copy constructor, but we must deal with old elements
{
    double* p = new double[a.sz];     // allocate new space
    for (int i = 0; i<a.sz; ++i) p[i] = a.elem[i];  // copy elements
    delete[] elem;                    // deallocate old space
    sz = a.sz;                        // set new size
    elem = p;                         // set new elements
    return *this;                     // return self-reference
}
```

By convention, an assignment operator returns a reference to the object assigned to. The notation for that is *this, which is explained in §17.10.

This implementation is correct, but when we look at it a bit we realize that we do a lot of redundant allocation and deallocation. What if the vector we assign to has more elements than the one we assign? What if the vector we assign to has the same number of elements as the vector we assign? In many applications, that last case is very common. In either case, we can just copy the elements into space already available in the target vector:

```
vector& vector::operator=(const vector& a)
{
    if (this==&a) return *this;       // self-assignment, no work needed

    if (a.sz<=space) {                // enough space, no need for new allocation
        for (int i = 0; i<a.sz; ++i) elem[i] = a.elem[i];  // copy elements
        sz = a.sz;
        return *this;
    }
    double* p = new double[a.sz];         // allocate new space
    for (int i = 0; i<a.sz; ++i) p[i] = a.elem[i];  // copy elements
    delete[] elem; // deallocate old space
    space = sz = a.sz; // set new size
    elem = p; // set new elements
    return *this; // return a self-reference
}
```

Here, we first test for self-assignment (e.g., v=v); in that case, we just do nothing. That test is logically redundant but sometimes a significant optimization. It does, however, show a common use of the this pointer checking if the argument a is the same object as the object for which a member function (here, operator=()) was called. Please convince yourself that this code actually works if we remove the this==&a line. The a.sz<=space case is also just an optimization. Please convince yourself that this code actually works if we remove the a.sz<space case.

## 19.2.6 Our vector so far

Now we have an almost real vector of doubles:

```
// an almost real vector of doubles:
class vector {
/* invariant:
   if 0<=n<sz, elem[n] is element n
   sz<=space;
   if sz<space there is space for (space-sz) doubles after elem[sz-1]
*/
public:
    int sz; // the size
    double* elem; // pointer to the elements (or 0)
    int space; // number of elements plus number of free slots
public:
    vector() : sz(0), elem(nullptr), space(0) { }
    explicit vector(int s) : sz(s), elem(new double[s]), space(s)
    {
        for (int i=0; i<sz; ++i) elem[i]=0; // elements are initialized
    }
    vector(const vector&); // copy constructor
    vector& operator=(const vector&); // copy assignment
    vector(vector&&); // move constructor
    vector& operator=(vector&&); // move assignment
    ~vector() { delete[] elem; } // destructor

    double& operator[](int n) { return elem[n]; } // access: return reference
    const double& operator[](int n) const { return elem[n]; }

    int size() const { return sz; }
    int capacity() const { return space; }

    void resize(int newsize); // growth
    void push_back(double d);
    void reserve(int newalloc);
};
```

Note how it has the essential operations (§18.4): constructor, default constructor, copy operations, destructor. It has an operation for accessing data (subscripting: [ ]) and for providing information about that data (size() and capacity()) and for controlling growth (resize(), push_back(), and reserve()).

## 19.3 Templates

But we don't just want vectors of doubles: we want to freely specify the element type for our vectors. For example:

- vector<double>
- vector<int>
- vector<Month>
- vector<Window*> // vector of pointers to Windows
- vector<vector<Record>> // vector of vectors of Records
- vector<char>

To do that, we must see how to define templates. We have used templates from day one, but until now we haven't had a need to define one. The standard library provides what we have needed so far, but we mustn't believe in magic, so we need to examine how the designers and implementers of the standard library provided facilities such as the vector type and the string function (§21.1, §B.5.4). This is not just of theoretical interest, because – as usual – the tools and techniques used for the standard library are among the most useful for our own code. For example, in Chapters 21 and 22, we show how templates can be used for implementing the standard library containers and algorithms. In Chapter 24, we show how to design matrices for scientific computation.

Basically, a *template* is a mechanism that allows a programmer to use types as parameters for a class or a function. The compiler then generates a specific class or function when we later provide specific types as arguments.

### 19.3.1 Types as template parameters

We want to make the element type a parameter to *vector*. So we take our *vector* and replace *double* with *T* where *T* is a parameter that can be given “values” such as *double*, *int*, *string*, *vector<Record>*, and *Window*. The C++ notation for introducing a type parameter *T* is the *template<typename T>* prefix, meaning “for all types *T*.” For example:

```
// an almost real vector of Ts:
template<typename T>
class vector {        // read "for all types T" (just like in math!)
    int sz;           // the size
    T* elem;          // a pointer to the elements
    int space;        // size + free space
public:
    vector() : sz(0), elem(nullptr), space(0) { }
    explicit vector(int s) : sz(s), elem(new T[s]), space(s)
    {                       // elements are initialized
        for (int i=0; i<sz; ++i) elem[i]=0;
    }
    vector(const vector&);    // copy constructor
    vector& operator=(const vector&);  // copy assignment
    vector(vector&&);         // move constructor
    vector& operator=(vector&&);  // move assignment
    ~vector() { delete[] elem; }    // destructor
    T& operator[](int n) { return elem[n]; }  // access: return reference
    const T& operator[](int n) const { return elem[n]; }
    int size() const { return sz; }     // the current size
    int capacity() const { return space; }
    void resize(int newsize);           // growth
    void push_back(const T& d);
    void reserve(int newalloc);
};
```

That's just our vector of doubles from §19.2.6 with double replaced by the template parameter T. We can use this class template vector like this:

```
vector<double> vd;          // T is double
vector<int> vi;             // T is int
vector<double*> vpd;        // T is double*
vector<vector<int>> vvi;    // T is vector<T>, in which T is int
```

One way of thinking about what a compiler does when we use a template is that it generates the class with the actual type (the template argument) in place of the template parameter. For example, when the compiler sees vector<char> in the code, it (somewhere) generates something like this:

```
class vector_char {
    int sz;                 // the size
    char* elem;             // a pointer to the elements
    int space;              // size + free space
public:
    vector_char() : sz(0), elem(nullptr), space(0) { }
    explicit vector_char(int s) : sz(s), elem(new char[s]), space(s)
    {                       // elements are initialized
        for (int i=0; i<sz; ++i) elem[i]=0;
    }
    vector_char(const vector_char&);          // copy constructor
    vector_char& operator=(const vector_char&); // copy-assignment
    vector_char(vector_char&&);               // move constructor
    vector_char& operator=(vector_char&&);    // move-assignment
    ~vector_char();                             // destructor
    char& operator[](int n) { return elem[n]; }   // access: return reference
    const char& operator[](int n) const { return elem[n]; }
    int size() const;                             // the current size
    int capacity() const;
    void resize(int newsize);                     // growth
    void push_back(const char& d);
    void reserve(int newalloc);
};
```

