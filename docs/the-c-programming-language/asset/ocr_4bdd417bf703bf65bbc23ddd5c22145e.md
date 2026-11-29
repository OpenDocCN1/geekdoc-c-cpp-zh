```
```cpp
template<typename T>
class X {
    friend T;
    friend class T; // redundant "class"
};
```
```

Often, there is a choice between making a class a member (a nested class) or a nonmember friend (§18.3.1).

# ### 19.4.1 Finding Friends

A friend must be previously declared in an enclosing scope or defined in the non-class scope immediately enclosing the class that is declaring it to be a **friend**. Scopes outside the innermost enclosing namespace scope are not considered for a name first declared as a **friend** (§7.3.1.2). Consider a technical example:

```
```cpp
class C1 { };        // will become friend of N::C
void f1();           // will become friend of N::C
```
```

```
```cpp
namespace N {
    class C2 { };        // will become friend of N::C
    void f2() { }        // will become friend of C

    class C {
        int x;
    public:
        friend class C1;    // OK (previously defined)
        friend void f1();

        friend class C3;    // OK (defined in enclosing namespace)
        friend void f3();
        friend class C4;    // First declared in N and assumed to be in N
        friend void f4();
    };

    class C3 { };           // friend of C
    void f3() { C x; x.x = 1; } // OK: friend of C
} // namespace N
```
```

```
```cpp
class C4 { };           // not friend of N::C
void f4() { N::C x; x.x = 1; } // error: x is private and f4() is not a friend of N::C
```
```

A friend function can be found through its arguments (§14.2.4) even if it was not declared in the immediately enclosing scope. For example:

```
```cpp
void f(Matrix& m)
{
    invert(m);      // Matrix's friend invert()
}
```
```