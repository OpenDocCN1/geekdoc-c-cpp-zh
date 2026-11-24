
More importantly, some programs simply can't be allowed to use free store. Such programs are typically embedded systems programs and/or safety-critical programs (see Chapter 25). In such programs, array gives us many of the advantages of vector without violating a crucial restriction (no free-store use).

Let's ask the opposite question: not “Why can't we just use vector?” but “Why not just use built-in arrays?” As we saw in §18.5, arrays can be rather ill behaved: they don't know their own size, they convert to pointers at the slightest provocation, they don't copy properly; array doesn't have those problems. For example:

```cpp
double* p = ad;        // error: no implicit conversion to pointer
double* q = ad.data(); // OK: explicit conversion
```

```cpp
template<class C> void printout(const C& c)
{
    for (int i = 0; i<c.size(); ++i) cout << c[i] << '\n';
}
```

This printout() can be called by an array as well as a vector:

```cpp
printout(ad);        // call with array
vector<int> vi;
// . . .
printout(vi);        // call with vector
```

This is a simple example of generic programming applied to data access. It works because the interface used for array and vector (size() and subscripting) is the same. Chapters 20 and 21 will explore this style of programming in some detail.

## 19.3.5 Template argument deduction

For a class template, you specify the template arguments when you create an object of some specific class. For example:

```cpp
array<char,1024> buf;        // for buf, T is char and N is 1024
array<double,10> b2;         // for b2, T is double and N is 10
```

For a function template, the compiler usually deduces the template arguments from the function arguments. For example:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_693_0.png)

```cpp
template<class T, int N> void fill(array<T,N>& b, const T& val)
{
    for (int i = 0; i<N; ++i) b[i] = val;
}
```

```cpp
void f()
{
    fill(buf, 'x');       // for fill(), T is char and N is 1024
                           // because that's what buf has
    fill(b2,0.0);         // for fill(), T is double and N is 10
                           // because that's what b2 has
}
```

Technically, fill(buf,'x') is shorthand for fill<char,1024>(buf,'x'), and fill(b2,0) is shorthand for fill<double,10>(b2,0), but fortunately we don't often have to be that specific. The compiler figures it out for us.

## 19.3.6 Generalizing vector

When we generalized vector from a class “vector of double” to a template “vector of T”, we didn’t review the definitions of push_back(), resize(), and reserve(). We must do that now because as they are defined in §19.2.2 and §19.2.3 they make assumptions that are true for doubles, but not true for all types that we’d like to use as vector element types:

- How do we handle a vector<X> where X doesn’t have a default value?
- How do we ensure that elements are destroyed when we are finished with them?

Must we solve those problems? We could say, “Don’t try to make vectors of types without default values” and “Don’t use vectors for types with destructors in ways that cause problems.” For a facility that is aimed at “general use,” such restrictions are annoying to users and give the impression that the designer hasn’t thought the problem through or doesn’t really care about users. Often, such suspicions are correct, but the designers of the standard library didn’t leave these warts in place. To mirror the standard library vector, we must solve these two problems.

We can handle types without a default by giving the user the option to specify the value to be used when we need a “default value”:

```cpp
template<class T> void vector<T>::resize(int newsize, T def = T());
```

That is, use T() as the default value unless the user says otherwise. For example:

```cpp
vector<double> v1;
v1.resize(100);       // add 100 copies of double(), that is, 0.0
v1.resize(200, 0.0);  // add 100 copies of 0.0 — mentioning 0.0 is redundant
v1.resize(300, 1.0);  // add 100 copies of 1.0
```

```cpp
struct No_default {
    No_default(int); // the only constructor for No_default
    // ...
};

vector<No_default> v2(10); // error: tries to make 10 No_default(s)
vector<No_default> v3;
v3.resize(100, No_default(2)); // add 100 copies of No_default(2)
v3.resize(200); // error: tries to make 100 No_default(s)
```

The destructor problem is harder to address. Basically, we need to deal with something really awkward: a data structure consisting of some initialized data and some uninitialized data. So far, we have gone a long way to avoid uninitialized data and the programming errors that usually accompany it. Now – as implementers of vector – we have to face that problem so that we – as users of vector – don’t have to in our applications.

First, we need to find a way of getting and manipulating uninitialized storage. Fortunately, the standard library provides a class allocator, which provides uninitialized memory. A slightly simplified version looks like this:

```cpp
template<class T> class allocator {
public:
    // ...
    T* allocate(int n); // allocate space for n objects of type T
    void deallocate(T* p, int n); // deallocate n objects of type T starting at p

    void construct(T* p, const T& v); // construct a T with the value v in p
    void destroy(T* p); // destroy the T in p
};
```

Should you need the full story, have a look in The C++ Programming Language, <memory> (§B.1.1), or the standard. However, what is presented here shows the four fundamental operators that allow us to

- Allocate memory of a size suitable to hold an object of type T without initializing
- Construct an object of type T in uninitialized space
- Destroy an object of type T, thus returning its space to the uninitialized state
- Deallocate uninitialized space of a size suitable for an object of type T

Unsurprisingly, an allocator is exactly what we need for implementing vector<>::reserve(). We start by giving vector an allocator parameter:

```cpp
template<class T, class A = allocator<T>> class vector {
  A alloc; // use allocate to handle memory for elements
  // ...
};
```

Except for providing an allocator – and using the standard one by default instead of using new – all is as before. As users of vector, we can ignore allocators until we find ourselves needing a vector that manages memory for its elements in some unusual way. As implementers of vector and as students trying to understand fundamental problems and learn fundamental techniques, we must see how a vector can deal with uninitialized memory and present properly constructed objects to its users. The only code affected is vector member functions that directly deal with memory, such as vector<T>::reserve():

```cpp
template<class T, class A>
void vector<T,A>::reserve(int newalloc)
{
  if (newalloc<=space) return; // never decrease allocation
  T* p = alloc.allocate(newalloc); // allocate new space
  for (int i=0; i<sz; ++i) alloc.construct(&p[i],elem[i]); // copy
  for (int i=0; i<sz; ++i) alloc.destroy(&elem[i]); // destroy
  alloc.deallocate(elem,space); // deallocate old space
  elem = p;
  space = newalloc;
}
```

We move an element to the new space by constructing a copy in uninitialized space and then destroying the original. We can't use assignment because for types such as string, assignment assumes that the target area has been initialized.

Given reserve(), vector<T,A>::push_back() is simple to write:

```cpp
template<class T, class A>
void vector<T,A>::push_back(const T& val)
{
  if (space==0) reserve(8); // start with space for 8 elements
  else if (sz==space) reserve(2*space); // get more space
  alloc.construct(&elem[sz],val); // add val at end
  ++sz; // increase the size
}
```

Similarly, vector<T,A>::resize() is not too difficult:

```cpp
template<class T, class A>
void vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    for (int i = sz; i < newsize; ++i) alloc.construct(&elem[i], val); // construct
    for (int i = newsize; i < sz; ++i) alloc.destroy(&elem[i]); // destroy
    sz = newsize;
}
```

Note that because some types do not have a default constructor, we again provide the option to supply a value to be used as an initial value for new elements.

The other new thing here is the destruction of “surplus elements” in the case where we are resizing to a smaller vector. Think of the destructor as turning a typed object into “raw memory.”

“Messing with allocators” is pretty advanced stuff, and tricky. Leave it alone until you are ready to become an expert.

## 19.4 Range checking and exceptions

We look at our vector so far and find (with horror?) that access isn’t range checked. The implementation of operator[] is simply

```cpp
template<class T, class A> T& vector<T,A>::operator[](int n)
{
    return elem[n];
}
```

So, consider:

```cpp
vector<int> v(100);
v[-200] = v[200]; // oops!
int i;
cin >> i;
v[i] = 999; // maul an arbitrary memory location
```

This code compiles and runs, accessing memory not owned by our vector. This could mean big trouble! In a real program, such code is unacceptable. Let’s try to improve our vector to deal with this problem. The simplest approach would be to add a checked access operation, called at():
