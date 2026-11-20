```
}
```

The famous number 42 in binary form would be:

```
int main()
{
    int x = 0b1010;
}
```

> **Important to remember** Values are values; they are some sequence of bits and bytes in memory. What can be different is the value representation. There are decimal, hexadecimal, octal, and binary representations of the value. These different forms of the same thing can be relevant to us humans. To a machine, it is all bits and bytes, transistors, and electrical current.

# CHAPTER 40 C++ STANDARDS

# 40.2.2 Digits Separators

In C++14, we can separate digits with a single quote to make it more readable:

```
int main()
{
    int x = 100'000'000;
}
```

The compiler ignores the quotes. The separators are only here for our benefit, for example, to split a large number into more readable sections.

# 40.2.3 Auto for Functions

We can deduce the function type based on the return statement value:

```
auto myintfn() // integer
{
    return 123;
}
```