```
Date(int, int);
// day, month, today's year
Date(int); // day, today's month and year
Date(); // default Date: today
Date(const char*); // date in string representation
// ...
```

Now, each constructor has the d, m, and y initialized unless it does it itself. For example: Date::Date(int dd)

```
:d{dd}
{
// check that the Date is valid
}
```

This is equivalent to:

```
Date::Date(int dd)
:d{dd}, m{today.m}, y{today.y}
{
// check that the Date is valid
}
```

# 16.2.8 In-Class Function Definitions

A member function defined within the class definition – rather than simply declared there – is taken ptg10564057