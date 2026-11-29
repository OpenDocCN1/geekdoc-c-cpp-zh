```
string f0();
```

```
string& r1 {var};
```

```
// lvalue reference, bind r1 to var (an lvalue)
```

```
string& r2 {f0()};
```

```
// lvalue reference, error : f() is an rvalue
```

```
string& r3 {"Princeton"};
```

```
// lvalue reference, error : cannot bind to temporar y
```

# Pointers, Arrays, and References

# Chapter 7

```
string&& rr1 {f0()};
```

```
// rvalue reference, fine: bind rr1 to rvalue (a temporar y)
```

```
string&& rr2 {var};
```

```
// rvalue reference, error : var is an lvalue
```

```
string&& rr3 {"Oxford"};
```

```
// rr3 refers to a temporar y holding "Oxford"
```

```
const string cr1& {"Harvard"}; // OK: make temporar y y and bind to cr1
```

The && declarator operator means “rvalue reference.” We do not use const rvalue references; most of the benefits from using rvalue references involve writing to the object to which it refers. Both a const lvalue reference and an rvalue reference can bind to an rvalue. However, the purposes will be fundamentally different: