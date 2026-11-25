
```cpp
class Vector {
  int sz;          // the size
  double* elem;    // a pointer to the elements
public:
  // ...
  double operator[](int n) { return elem[n]; }  // return element
};
```

That looks good, and especially it looks simple, but unfortunately it is too simple. Letting the subscript operator (operator[]()) return a value enables reading but not writing of elements:

```cpp
Vector v(10);
double x = v[2];   // fine
v[3] = x;          // error: v[3] is not an lvalue (§3.3)
```

Here, v[3] is interpreted as a call v.operator[](3), and that call returns the value of v's element number 3. For this overly naive Vector, v[3] is a floating-point value, not a floating-point variable.

> TRY THIS
> 
> Make a version of this Vector that is complete enough to compile and see what error message your compiler produces for v[3]=x;.

Our next try is to let operator[]() return a pointer to the appropriate element:

```cpp
class Vector {
  // ...
  double* operator[](int n) { return &elem[n]; }  // return pointer
};
```

Given that definition, we can write

```cpp
Vector v(10);
for (int i=0; i<v.size(); ++i) {
  *v[i] = i;       // works, but still too ugly
  cout << *v[i];
}
```

Here, v[i] is interpreted as a call v.operator[](i), and that call returns a pointer to v's element number i. The problem is that we have to write * to dereference that pointer to get to the element. That's almost as bad as having to write set() and get(). Returning a reference from the subscript operator solves this problem:

```cpp
class Vector {
  // ...
  double& operator[](int n) { return elem[n]; }   // return a reference
  const double& operator[](int n) const { return elem[n]; }  // return a const& for a const (§8.7.4)
};
```

References are not just for function arguments.

Now we can write

```cpp
Vector v(10);
for (int i=0; i<v.size(); ++i) { // works!
    v[i] = i; // v[i] returns a reference element i
    cout << v[i];
}
```

We have achieved the conventional notation: `v[i]` is interpreted as a call `v.operator[](i)`, and that returns a reference to v's element number i.

Since vectors are often passed by `const` reference, the `const` version of `operator[]()` is an essential addition. That version can return a plain `double`, rather than a `double&`.

## 17.3 List initialization

Consider yet again our Vector:

```cpp
class Vector {
    int sz; // the size
    double* elem; // a pointer to the elements
public:
    Vector(int s):sz{s}, elem{new double[s]} { ... } // constructor: allocates memory
    ~Vector() { delete[] elem; } // destructor: deallocates memory
    ...
}
```

That's fine, but we would like to initialize a Vector with a list of values. For example:

```cpp
Vector v1 = {1.2, 7.89, 12.34};
```

Just setting the size and then assigning the values we want is tedious and error-prone:

```cpp
Vector v2(2); // tedious and error-prone
v2[0] = 1.2;
v2[1] = 7.89;
v2[2] = 12.34; // Ouch! range error
```

So how do we write a constructor that accepts an initializer list as its argument? A { }-delimited list of elements of type T is presented to the programmer as an object of the standard-library type `initializer_list<T>`, a list of Ts. Its first element is identified by `begin()` and the end of the list by `end()`, so we can write:

```cpp
class Vector {
    int sz; // the size
    double* elem; // a pointer to the elements
public:
    Vector(int s) // constructor (s is the element count)
        :sz{s}, elem{new double[s]} // uninitialized memory for elements
    {
        for (int i = 0; i<sz; ++i)
            elem[i] = 0.0; // initialize to a default value
    }

    Vector(initializer_list<double> lst)     // initializer-list constructor
        :sz(lst.end()-lst.begin()),          // uninitialized memory for elements
         elem(new double[sz]) {              // initialize using std::copy()
        copy(lst.begin(),lst.end(),elem);
    }
    ...
};
```

We used the standard-library copy algorithm. It copies a sequence of elements identified by its first two arguments (here, the initializer_list's begin() and end()) into the memory identified by its third argument (here, elem). This style of code is pervasive in the standard library, and is described briefly in §17.6 and in detail in Chapter 19 and Chapter 21.

Member initializers must appear in the order of the members themselves. This means that we can use a member as part of subsequent member initializers (here, as we did with sz).

```cpp
Vector v1 = {1,2,3};     // three elements 1.0, 2.0, 3.0
Vector v2(3);            // three elements each with the (default) value 0.0
```

Note how we use ( ) for an element count and { } for element lists. We need a notation to distinguish them. For example:

```cpp
Vector v1(3);     // one element with the value 3.0
Vector v2{3};     // three elements each with the (default) value 0.0
```

This is not very elegant, but it is effective. If there is a choice, the compiler will interpret a value in a { } list as an element value and pass it to the initializer-list constructor as an element of an initializer_list.

In most cases – including all cases we will encounter in this book – the = before an { } initializer list is optional, so we can write

```cpp
Vector v11 = {1,2,3};     // three elements 1.0, 2.0, 3.0
Vector v12 {1,2,3};       // three elements 1.0, 2.0, 3.0
```

The difference is purely one of style.

Note that we pass initializer_list<double> by value. That was deliberate and required by the language rules: an initializer_list is simply a handle to elements allocated “elsewhere.”

Naturally, when we can initialize a Vector with a list, we expect to be able to assign a list to a Vector. For example:

```cpp
v1 = {7,8,9,0};
```

For that, we define Vector::operator=(initializer_list<double>).

## 17.4 Copying and moving

Consider again our incomplete Vector:

```cpp
class Vector {
    int sz;             // the size
    double* elem;       // a pointer to the elements
public:
    Vector(int s):sz(s), elem(new double[s]){ /* ... */ }  // constructor: allocates memory
    ~Vector() { delete[] elem; }     // destructor: deallocates memory
    // ...
};
```

Let's try to copy one of these vectors:

```cpp
void f(int n)
{
    Vector v(3);        // define a vector of 3 elements
    v[2] = 2.2;
    Vector v2 = v;      // what happens here?
    // ...
}
```

Ideally, v2 becomes a copy of v (that is, = makes copies), that is, v2.size()==v.size() and v2[i]==v[i] for all i is in the range [0:v.size()). Furthermore, all memory is returned to the free store upon exit from f(). That's what the standard-library vector does (of course), but it's not what happens for our still-far-too-simple Vector. If you are lucky, your compiler will warn you.

Our task is to improve our Vector to get it to handle such examples correctly, but first let's figure out what our current version actually does. Exactly what does it do wrong? How? And why? Once we know that, we can probably fix the problems. More importantly, we have a chance to recognize and avoid similar problems when we see them in other contexts.

The default meaning of copying for a class is "Copy all the data members." That often makes perfect sense. For example, we copy a Point by copying its coordinates. But for a pointer member, just copying the members causes problems. In particular, for the Vectors in our example, it means that after the copy, we have v.sz==v2.sz and v.elem==v2.elem so that our vectors look like this:

![](img/6af7720f6819df1efc73b9c641320024_500_0.png)

That is, v2 doesn't have a copy of v's elements; it shares v's elements. We could write

```cpp
v[1] = 99;      // modify v
v2[0] = 88;     // modify v2
cout << v[1] << " " << v2[1];
```

The result would be the output 88 99. That wasn't what we wanted. Had there been no "hidden" connection between v and v2, we would have gotten the output 0 0, because we never wrote to v[0] or to v2[1]. You could argue that the behavior we get is "interesting", "neat", or "sometimes"
