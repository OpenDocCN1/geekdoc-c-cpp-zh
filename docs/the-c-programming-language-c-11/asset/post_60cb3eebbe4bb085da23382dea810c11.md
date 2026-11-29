
Overloading -> is primarily useful for creating “smart pointers,” that is, objects that act like pointers and in addition perform some action whenever an object is accessed through them. The standard-library “smart pointers” unique_ptr and shared_ptr (§5.2.1) provide operator->.

As an example, we could define a class Disk_ptr for accessing objects stored on disk. Disk_ptr’s constructor takes a name that can be used to find the object on disk. Disk_ptr::operator->() brings the object into main memory when accessed through its Disk_ptr, and Disk_ptr’s destructor eventually writes the updated object back out to disk:

```
template<typename T>
class Disk_ptr { // string identifier;
    T* in_core_address;
    // ...
public:
    Disk_ptr(const string& s) : identifier(s), in_core_address(nullptr) {}
    ~Disk_ptr() { write_to_disk(in_core_address,identifier); }

    T* operator->()
    {
        if (in_core_address == nullptr)
            in_core_address = read_from_disk(identifier);
        return in_core_address;
    }
};
```

Disk_ptr might be used like this:

```
struct Rec {
    string name;
    // ...
};

void update(const string& s)
{
    Disk_ptr<Rec> p {s}; // Get Disk_ptr for s
    p->name = "Roscoe"; // update s: if necessary, first retrieve from disk
    // ...
} // p’s destructor writes back to disk
```

Naturally, a realistic program would contain error-handling code and use a less naive way of interacting with the disk.

For ordinary pointers, use of -> is synonymous with some uses of unary * and []. Given a class Y for which ->, *, and [] have their default meaning and a Y* called p, then:

```
p->m == (*p).m // is true
(*p).m == p[0].m // is true
p->m == p[0].m // is true
```

As usual, no such guarantee is provided for user-defined operators. The equivalence can be provided where desired:

```
template<typename T>
class Ptr {
    Y* p;
public:
    Y* operator->() { return p; } // dereference to access member
    Y& operator*() { return *p; } // dereference to access whole object
    Y& operator[](int i) { return p[i]; } // dereference to access element
    // ...
};
```

If you provide more than one of these operators, it might be wise to provide the equivalence, just as it is wise to ensure that ++x and x+=1 have the same effect as x=x+1 for a simple variable x of some class X if +=, ==, and + are provided.

The overloading of -> is important to a class of interesting programs and is not just a minor curiosity. The reason is that indirection is a key concept and that overloading -> provides a clean, direct, and efficient way of representing indirection in a program. Iterators (Chapter 33) provide an important example of this.

Operator -> must be a non-static member function. If used, its return type must be a pointer or an object of a class to which you can apply ->. The body of a template class member function is only checked if the function is used (§26.2.1), so we can define operator->() without worrying about types, such as Ptr<Int>, for which -> does not make sense.

Despite the similarity between -> and . (dot), there is no way of overloading operator . (dot).

## 19.2.4 Increment and Decrement

Once people invent “smart pointers,” they often decide to provide the increment operator ++ and the decrement operator -- to mirror these operators’ use for built-in types. This is especially obvious and necessary where the aim is to replace an ordinary pointer type with a “smart pointer” type that has the same semantics, except that it adds a bit of run-time error checking. For example, consider a troublesome traditional program:

```
void f(X* a) // traditional use
{
    X v[200];
    X* p = &v[0];
    --p;
    p = a; // oops: p out of range, uncaught
    ++p;
    *p; // OK
}
```

Here, we might want to replace the X* with an object of a class Ptr<X> that can be dereferenced only if it actually points to an X. We would also like to ensure that p can be incremented and decremented only if it points to an object within an array and the increment and decrement operations yield an object within that array. That is, we would like something like this:

```
void f2(Ptr<X> a)       // checked
{
    X v[100];
    Ptr<X> p(&v[0],v);
    p--;
    p = a;              // run-time error: p out of range
    ++p;
    *p = a;             // OK
}
```

The increment and decrement operators are unique among C++ operators in that they can be used as both prefix and postfix operators. Consequently, we must define prefix and postfix increment and decrement for Ptr<X>. For example:

```
template<typename T>
class Ptr {
    T* ptr;
    T* array;
    int sz;
public:
    template<int N>
    Ptr(T* p, T(&a)[N]);        // bind to array a, sz==N, initial value p
    Ptr(T* p, T* a, int s);     // bind to array a of size s, initial value p
    Ptr(T* p);                  // bind to single object, sz==0, initial value p

    Ptr& operator++();          // prefix
    Ptr operator++(int);        // postfix

    Ptr& operator--();          // prefix
    Ptr operator--(int);        // postfix

    T& operator*();
};
```

The int argument is used to indicate that the function is to be invoked for postfix application of ++. This int is never used; the argument is simply a dummy used to distinguish between prefix and postfix application. The way to remember which version of an operator++ is prefix is to note that the version without the dummy argument is prefix, exactly like all the other unary arithmetic and logical operators. The dummy argument is used only for the “odd” postfix ++ and --.

Consider omitting postfix ++ and -- in a design. They are not only odd syntactically, they tend to be marginally harder to implement than the prefix versions, less efficient, and less frequently used. For example:

```
template<typename T>
Ptr<T>& Ptr<T>::operator++()    // return the current object after incrementing
{
    // ... check that ptr+1 can be pointed to ...
    ++ptr;
    return *this;
}
```

```
template<typename T>
Ptr Ptr<T>::operator++(int)    // increment and return a Ptr with the old value
{
    // ... check that ptr+1 can be pointed to ...
    Ptr<T> old (ptr, array, sz);
    ++ptr;
    return old;
}
```

The pre-increment operator can return a reference to its object. The post-increment operator must make a new object to return.

Using Ptr, the example is equivalent to:

```
void f3(T a)        // checked
{
    T v[200];
    Ptr<T> p(&v[0], v, 200);    // suffix: p--
    p.operator--(0);    // prefix p--
    p.operator++( ) = a;    // prefix ++p
    p.operator++( );    // OK
    p.operator--( ) = a;
}
```

Completing class Ptr is left as an exercise. A pointer template that behaves correctly with respect to inheritance is presented in §27.2.2.

## 19.2.5 Allocation and Deallocation

Operator new (§11.2.3) acquires its memory by calling an operator new(). Similarly, operator delete frees its memory by calling an operator delete(). A user can redefine the global operator new() and operator delete() or define operator new() and operator delete() for a particular class.

Using the standard-library type alias size_t (§6.2.8) for sizes, the declarations of the global versions look like this:

```
void* operator new(size_t);        // use for individual object
void* operator new[](size_t);    // use for array
void operator delete(void*, size_t);    // use for individual object
void operator delete[](void*, size_t);    // use for array
```

```
// for more versions, see §11.2.4
```

That is, when new needs memory on the free store for an object of type X, it calls operator new(sizeof(X)). Similarly, when new needs memory on the free store for an array of N objects of type X, it calls operator new(N*sizeof(X)). A new expression may ask for more memory than is indicated by N*sizeof(X), but it will always do so in terms of a number of characters (i.e., a number of bytes). Replacing the global operator new() and operator delete() is not for the fainthearted and not recommended. After all, someone else might rely on some aspect of the default behavior or might even have supplied other versions of these functions.
