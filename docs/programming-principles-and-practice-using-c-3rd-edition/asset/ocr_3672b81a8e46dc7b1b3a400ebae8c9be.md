However, that’s tedious and opens the opportunity for errors. It is better to let the compiler do simple, repetitive “mechanical” things. The compiler is better at such tasks than we are, and it doesn’t get bored.

If we don’t initialize the first enumerator, the count starts with 0. For example:

```
```cpp
enum class Day {
    monday, tuesday, wednesday, thursday, friday, saturday, sunday
};
```
```

Here monday is represented as 0 and sunday is represented as 6. Starting with 0 is often a good choice.

We can use our Month like this:

```
```cpp
Month m1 = Month::feb;
Month m2 = feb;        // error: feb is not in scope
Month m3 = 7;          // error: can't assign an int to a Month
Month m4 = Month(7);   // OK: explicit conversion
Month m5(7);           // OK: explicit initialization
int x1 = m1;           // error: can't assign a Month to an int
int x2 = int(m1);      // error: narrowing conversion
int x3 = to_int(m1);   // OK: convert Month to int; see below
```
```

Month is a separate type from its “underlying type” int. Every Month has an equivalent integer value, but most ints do not have a Month equivalent. For example, we really do want this initialization to fail:

```
```cpp
Month bad = 9999;      // error: can't convert an int to a Month
```
```

The explicit(Month) constructor is unchecked so use it only when you are certain that the value to be converted really fits your idea of a Month. We cannot define a constructor for an enumeration to check initializer values, but it is trivial to write a simple checking function:

```
```cpp
Month int_to_month(int x) // checked conversion
{
    if (x<to_int(Month::jan) || to_int(Month::dec)<x)
        error("bad month");
    return Month(x);
}
```
```

We use the to_int(Month::jan) notation to get the int representation of Month::jan. For example:

```
```cpp
void f(int m)
{
    Month mm = int_to_month(m);
    // ...
}
```
```

The ways of converting a Month to its underlying type int are a bit messy, so in PPP_support, we define a function to do it: