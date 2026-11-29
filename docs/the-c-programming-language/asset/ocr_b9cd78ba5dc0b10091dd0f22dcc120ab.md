type ostream; cout is the standard output stream and cerr is the standard stream for reporting errors. By default, values written to cout are converted to a sequence of characters. For example, to output the decimal number 10, we can write:

```
void f()
{
    cout << 10;
}
```

This places the character 1 followed by the character 0 on the standard output stream. Equivalently, we could write:

```
void g()
{
    int i{10};
    cout << i;
}
```

Output of different types can be combined in the obvious way:

```
void h(int i)
{
    cout << "the value of i is ";
    cout << i;
    cout << "\\n";
}
```

For h(10), the output will be:

the value of i is 10

People soon tire of repeating the name of the output stream when outputting several related items. Fortunately, the result of an output expression can itself be used for further output. For example:

```
void h2(int i)
{
    cout << "the value of i is " << i << "\\n";
}
```

This h2() produces the same output as h().

A character constant is a character enclosed in single quotes. Note that a character is output as a character rather than a numerical value. For example:

```
void k()
{
    int b = 'b';      // note: char implicitly converted to int
    char c = 'a';
    cout << 'a' << b << c;
}
```

The integer value of the character 'b' is 98 (in the ASCII encoding used on the C++ implementation that I used), so this will output a98c.