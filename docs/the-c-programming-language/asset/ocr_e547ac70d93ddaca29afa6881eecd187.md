Using the (old) `{}` syntax would leave us open to narrowing errors. For example:

```
~~~cpp
template<typename Scalar>
class complex {                    // old style
    Scalar re, im;
public:
    complex() :re(0), im(0) { }
    template<typename T>
    complex(T rr, T ii =0) :re(rr), im(ii) { }

    complex(const complex&) = default;    // copy constructor
    template<typename T>
    complex(const complex<T>& c) : re(c.real()), im(c.imag()) { }
    // ...
};

complex<float> cf4 (2.1,2.9);    // ouch! narrows
complex<float> cf5 (cd);        // ouch! narrows
~~~
```

I consider this yet another reason to be consistent in the use of the `{}` notation for initialization.

# ### 23.4.6.1 Templates and Constructors

To minimize the chances of confusion, I explicitly added a default copy constructor. Leaving it out would not change the meaning of the definition: *complex* would still get a default copy constructor. For technical reasons, a template constructor is never used to generate a copy constructor, so without the explicitly declared copy constructor, a default copy constructor would have been generated. Similarly, copy assignments, move constructors, and move assignments (§17.5.1, §17.6, §19.3.1) must be defined as non-template operators or the default versions will be generated.

# ### 23.4.6.2 Templates and *virtual*

A member template cannot be *virtual*. For example:

```
~~~cpp
class Shape {
    // ...
    template<typename T>
        virtual bool intersect(const T&) const =0;    // error: virtual template
};
~~~
```

This must be illegal. If it were allowed, the traditional virtual function table technique for implementing virtual functions (§3.2.3) could not be used. The linker would have to add a new entry to the virtual table for class *Shape* each time someone called *intersect()* with a new argument type. Complicating the implementation of the linker in this way was considered unacceptable. In particular, handling dynamic linking would require implementation techniques rather different from what is most commonly used.