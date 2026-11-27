of the selected constructor is not an rvalue reference to the object's type (possibly cv-qualified), overload resolution is performed again, considering the object as an lvalue. [ Note: This two-stage overload resolution must be performed regardless of whether copy elision will occur. It determines the constructor to be called if elision is not performed, and the selected constructor must be accessible even if the call is elided. — end note]

```
4 [ Example:
class Thing {
public:
    Thing();
    ~Thing();
    Thing(Thing&&);
    Thing(const Thing&);
private:
    Thing(const Thing&);
};

Thing f(bool b) {
    Thing t;
    if (b)
        throw t;    // OK: Thing(Thing&&) used (or elided) to throw t
    return t;       // OK: Thing(Thing&&) used (or elided) to return t
}

Thing t2 = f(false);    // OK: no extra copy/move performed, t2 constructed by call to f

struct Weird {
    Weird();
    Weird(Weird&);
};

Weird g() {
    Weird w;
    return w;       // OK: first overload resolution fails, second overload resolution selects Weird(Weird&)
}
- end example]
```