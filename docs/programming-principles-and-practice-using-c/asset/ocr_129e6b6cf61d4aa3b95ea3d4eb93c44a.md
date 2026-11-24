```
cout << 1234 << '\n' << 0x4d2 << '\n' << 02322 << '\n';
```

In decimal form, this will print

1234 1234 1234

As you might have noticed, showbase persists, just like oct and hex. The manipulator noshowbase reverses the action of showbase, reverting to the default, which shows each number without its base.

In summary, the integer output manipulators are:

| Integer output manipulations |
| :--- |
| oct use base-8 (octal) notation |
| dec use base-10 (decimal) notation |
| hex use base-16 (hexadecimal) notation |
| showbase prefix 0 for octal and 0x for hexadecimal |
| noshowbase don't use prefixes |

# 11.2.2 Integer input

By default, >> assumes that numbers use the decimal notation, but you can tell it to read hexadecimal or octal integers:

```
int a;
int b;
int c;
int d;
cin >> a >> hex >> b >> oct >> c >> d;
cout << a << '\n' << b << '\n' << c << '\n' << d << '\n';
```

If you type in

1234 4d2 2322 2322

this will print

1234 1234 1234 1234

Note that this implies that oct, dec, and hex "stick" for input, just as they do for output.