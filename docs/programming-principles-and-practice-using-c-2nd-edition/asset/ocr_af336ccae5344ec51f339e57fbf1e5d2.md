and used – even in different source files. A linker for C doesn't do that kind of checking. To call a function defined in C from C++ and to have a function defined in C++ called from C, we need to tell the compiler what we are doing:

```
// calling C function from C++:

extern "C" double sqrt(double); // link as a C function

void my_c_plus_plus_fct()
{
    double sr = sqrt(2);
}
```

Basically extern "C" tells the compiler to use C linker conventions. Apart from that, all is normal from a C++ point of view. In fact, the C++ standard sqrt(double) usually is the C standard library sqrt(double). Nothing is required from the C program to make a function callable from C++ in this way. C++ simply adapts to the C linkage convention.

We can also use extern "C" to make a C++ function callable from C:

```
// C++ function callable from C:

extern "C" int call(S* p, int i)
{
    return p->f(i);
}
```

In a C program, we can now call the member function f() indirectly, like this:

```
/* call C++ function from C */

int call(S* p, int i);
struct S* make_S(int,const char*);

void my_c_fct(int i)
{
    ...
    struct S* p = make_S(x,"foo");
    int x = call( f(p,i));
    ...
}
```

No mention of C++ is needed (or possible) in C for this to work.