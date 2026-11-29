to be an inline (§12.1.5) member function. That is, in-class definition of member functions is for small, rarely modified, frequently used functions. Like the class definition it is part of, a member function defined in-class can be replicated in several translation units using #include. Like the class itself, the member function’s meaning must be the same wherever it is #included (§15.2.3).

A member can refer to another member of its class independently of where that member is defined (§6.3.4). Consider:

```
```cpp
class Date {
public:
void add_month(int n) {m+=n; }
// increment the Date's m
// ...
private:
int d, m, y;
};
```
```

That is, function and data member declarations are order independent. I could equivalently have written:

# Section 16.2.8

# In-Class Function Definitions

```
```cpp
class Date {
public:
```
```