# Chapter 19

```
template<typename T>
class Ptr {
    Y* p;
public:
    Y* operator->() { return p; }
    // dereference to access member
    Y& operator*() { return *p; }
    // dereference to access whole object
    Y& operator[](int i) { return p[i]; }
    // dereference to access element
    // ...
};
```

If you provide more than one of these operators, it might be wise to provide the equivalence, just as it is wise to ensure that ++x and x+=1 have the same effect as x=x+1 for a simple variable x of some class X if ++, +=, =, and + are provided.

The overloading of -> is important to a class of interesting programs and is not just a minor curiosity. The reason is that indirection is a key concept and that overloading -> provides a clean, direct, and efficient way of representing indirection in a program. Iterators (Chapter 33) provide an important example of this.

Operator -> must be a non-static member function. If used, its return type must be a pointer or an object of a class to which you can apply -> . The