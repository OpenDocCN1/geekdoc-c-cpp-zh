```
// error : possible truncation
char c3 {val2};
// error : possible narrowing
char c4 {24};
// OK: 24 can be represented exactly as a char
char c5 {264};
// error (assuming 8-bit chars): 264 cannot be represented as a char int x4
{2.0};
// error : no double to int value conversion
// ...
}
```

See §10.5 for the conversion rules for built-in types.

There is no advantage to using {} initialization, and one trap, when using auto to get the type determined by the initializer. The trap is that if the initializer is a {}-list, we may not want its type deduced (§6.3.6.2). For example:

```
auto z1 {99};
// z1 is an initializer_list<int>
```

```
auto z2 = 99;
// z2 is an int
```

So prefer = when using auto.