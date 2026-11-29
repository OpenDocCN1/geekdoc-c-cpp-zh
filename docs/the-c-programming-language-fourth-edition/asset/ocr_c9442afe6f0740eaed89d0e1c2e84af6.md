```
case -1:
// s1 < s2
// ...
break;
case 1:
// s1 > s2
// ...
break;
}
}
```

The collate member functions compare [b:e) ranges of C rather than basic_strings or zero-termi-ptg10564057

nated C-style strings. In particular, a C with the numeric value 0 is treated as an ordinary character rather than as a terminator.

The standard-library string is not locale sensitive. That is, it compares strings according to the rules of the implementation's character set (§6.2.3). Furthermore, the standard string does not provide a direct way of specifying comparison criteria (Chapter 36). To do a locale-sensitive comparison, we can use a collate's compare(). For example:

```
void f(const string& s1, const string& s2, const string& name)
{
bool b {s1==s2};
// compare using implementation's character set values
```