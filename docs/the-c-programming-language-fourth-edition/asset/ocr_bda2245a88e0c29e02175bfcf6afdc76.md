```
X a[] {1,2,3};
// initialize array elements
```

```
vector<X> v {1,2,3,4};
// initialize vector elements
}
```

# Construction, Cleanup, Copy, and Move

# Chapter 17

For this reason, {} initialization is sometimes referred to as *universal* initialization: the notation can be used everywhere. In addition, {} initialization is *uniform*: wherever you initialize an object of type X with a value v using the {v} notation, the same value of type X (X{v}) is created.

The = and () notations for initialization (§6.3.5) are not universal. For example: struct Y : X {

```
X m;
Y(int a) : X(a), m=a { };
// syntax error: can't use = for member initialization
};
X g(1); // initialize global var iable
void f(int a)
{
X def(); // function returning an X (supr ise!?)
```