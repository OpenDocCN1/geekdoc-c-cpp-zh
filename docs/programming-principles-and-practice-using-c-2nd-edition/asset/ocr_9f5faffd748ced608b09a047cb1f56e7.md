```
// check row:
int field1 = from_string<int>(matches[1]);
int field2 = from_string<int>(matches[2]);
int field3 = from_string<int>(matches[3]);
// ...
}
```

The syntax of regular expressions is based on characters with special meaning (Chapter 23):

| Character | Meaning |
|---|---|
| . | any single character (a "wildcard") |
| [ | character class |
| { | count |
| ( | begin grouping |
| ) | end grouping |
| \\ | next character has a special meaning |
| * | zero or more |
| + | one or more |
| ? | optional (zero or one) |
| | | alternative (or) |
| ^ | start of line; negation |
| $ | end of line |

| Pattern | Meaning |
|---|---|
| { n } | exactly n times |
| { n, } | n or more times |
| { n,m } | at least n and at most m times |
| * | zero or more, that is, {0,} |
| + | one or more, that is, {1,} |
| ? | optional (zero or one), that is {0,1} |