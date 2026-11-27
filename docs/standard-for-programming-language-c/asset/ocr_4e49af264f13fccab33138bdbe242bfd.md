- end example]

2 Member functions and static data members of a nested class can be defined in a namespace scope enclosing the definition of their class. [Example:

```
```cpp
struct enclose {
    struct inner {
        static int x;
        void f(int i);
    };
};

int enclose::inner::x = 1;

void enclose::inner::f(int i) { /* ... */ }
```
```

- end example]

3 If class X is defined in a namespace scope, a nested class Y may be declared in class X and later defined in the definition of class X or be later defined in a namespace scope enclosing the definition of class X. [Example:

```
```cpp
class E {
    class I1;
    class I2;        // forward declaration of nested class
    class I1 { };    // definition of nested class
};
class E::I2 { };     // definition of nested class
```
```

- end example]

4 Like a member function, a friend function (11.3) defined within a nested class is in the lexical scope of that class; it obeys the same rules for name binding as a static member function of that class (9.2.3), but it has no special access rights to members of an enclosing class.

# 9.2.6 Nested type names

1 Type names obey exactly the same scope rules as other names. In particular, type names defined within a class definition cannot be used outside their class without qualification. [Example:

```
```cpp
struct X {
    typedef int I;
    class Y { /* ... */ };
    I a;
};

I b;        // error
Y c;        // error
X::Y d;     // OK
X::I e;     // OK
```
```

- end example]

# 9.3 Unions

1 In a union, a non-static data member is active if its name refers to an object whose lifetime has begun and has not ended (3.8). At most one of the non-static data members of an object of union type can be active at any time; that is, the value of at most one of the non-static data members can be stored in a union at any time. [Note: One special guarantee is made in order to simplify the use of unions: If a standard-layout union contains several standard-layout structs that share a common initial sequence (9.2), and if a non-static data member of an object of this standard-layout union type is active and is one of the standard-layout structs, it