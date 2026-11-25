```
int n = m; // OK: we can assign a Month to an int
Month mm = Month(7); // convert int to Month (unchecked)
```

Obviously, “plain” enums are less strict than enum classes. Their enumerators can “pollute” the scope in which their enumerator is defined. That can be a convenience, but it occasionally leads to surprises. For example, if you try to use this Month together with the iostream formatting mechanisms (§11.2.1), you will find that dec for December clashes with dec for decimal.

Similarly, having an enumeration value convert to int can be a convenience (it saves us from being explicit when we want a conversion to int), but occasionally it leads to surprises. For example:

```
void my_code(Month m)
{
    if (m==17) do_something(); // huh: 17th month?
    if (m==monday) do_something_else(); // huh: compare month to
} // Monday?
```

If Month is an enum class, neither condition will compile. If monday is an enumerator of a “plain” enum, rather than an enum class, the comparison of a month to Monday would succeed, most likely with undesirable results.

Prefer the simpler and safer enum classes to “plain” enums, but expect to find “plain” enums in older code: enum classes are new in C++11.

# 9.6 Operator overloading

You can define almost all C++ operators for class or enumeration operands. That’s often called operator overloading. We use it when we want to provide conventional notation for a type we design. For example:

```
enum class Month {
    Jan=1, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec
};
```

```
Month operator++(Month& m) // prefix increment operator
{
    m = (m==Month::Dec) ? Month::Jan : Month(int(m)+1); // “wrap around”
    return m;
}
```