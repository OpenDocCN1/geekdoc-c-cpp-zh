```
b());

void Base::b() {
    cout << "Base::b()" << endl;
}

Derived::Derived() {
    cout << "Derived::Derived() " << endl;
}

void Derived::a() {
    cout << "Derived::a()" << endl;
    c();
}

void Derived::b() {
    cout << "Derived::b()" << endl;
}

void Derived::c() {
    cout << "Derived::c()" << endl;
}
[ . . . ]
```

# EXAMPLE 6.12 src/derivation/exercise/main.cpp

```
[ . . . ]
int main (int argc, char** argv) {
    Base b;
    Derived d;

    cout << "Objects Created" << endl;
    b.b();
    cout << "Calling derived methods" << endl;
    d.a();
    d.b();
    d.c();
    cout << "... via base class pointers..." << endl;
    Base* bp = &d;
    bp->a();
    bp->b();
    bp->c();
    //d.c(false);
}
[ . . . ]
```