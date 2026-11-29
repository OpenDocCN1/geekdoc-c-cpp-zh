```
// invoke ::operator!(X)

int f(int x) { /* ... */ return !x; }

// invoke the built-in ! for ints

};
```

In particular, the standard iostream library defines << member functions to output built-in types, and a user can define << to output user-defined types without modifying class ostream (§38.4.2).

# 18.3 A Complex Number Type

The implementation of complex numbers presented in §18.1 is too restrictive to please anyone. For example, we would expect this to work:

```
void f()
{

complex a {1,2};

complex b {3};

complex c {a+2.3};

complex d {2+b};

b = c*2*c;

ptg10564057

}
```

In addition, we would expect to be provided with a few additional operators, such as == for comparison and << for output, and a suitable set of mathematical functions, such as sin() and sqrt().