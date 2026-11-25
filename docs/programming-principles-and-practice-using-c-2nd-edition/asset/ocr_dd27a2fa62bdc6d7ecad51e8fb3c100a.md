Within a member function, we can refer to other members by their unqualified name:

```
struct Date {
    int d, m, y;
    int day() const { return d; }
    // ...
};
```

Such unqualified names refer to the member of the object for which the member function was called:

```
void f(Date d1, Date d2)
{
    d1.day();     // will access d1.d
    d2.day();     // will access d2.d
    // ...
}
```

# A.12.1.1 The this pointer

If we want to be explicit when referring to the object for which the member function is called, we can use the predefined pointer this:

```
struct Date {
    int d, m, y;
    int month() const { return this->m; }
    // ...
};
```

A member function declared const (a const member function) cannot modify the value of a member of the object for which it is called:

```
struct Date {
    int d, m, y;
    int month() const { ++m; } // error: month() is const
    // ...
};
```

For more information about const member functions, see §9.7.4.