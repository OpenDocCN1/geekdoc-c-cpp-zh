```
private:
int sz;
double* p;
};

void f(int ss)
{
    Vector v(s);
    Vector v2 = v; // use copy constructor
    // ...
    v = v2; // use copy assignment
    // ...
}
```

By default (that is, unless you define a copy constructor and a copy assignment), the compiler will generate copy operations for you. The default meaning of copy is memberwise copy; see also §14.2.4 and §18.2.

# A.12.4 Derived classes

A class can be defined as derived from other classes, in which case it inherits the members of the classes from which it is derived (its base classes):

```
struct B {
int mb;
void fb() {};
};
```

```
class D : B {
int md;
void fd();
};
```

Here B has two members, mb and fb(), whereas D has four members, mb, fb(), md, and fd().

Like members, bases can be public or private:

```
Class DD : public B1, private B2 {
    // ...
};
```

So, the public members of B1 become public members of DD, whereas the public members of B2 become private members of DD. A derived class has no special ac-