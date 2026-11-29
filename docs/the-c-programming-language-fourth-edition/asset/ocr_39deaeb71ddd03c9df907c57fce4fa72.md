```
void f()
{
char p[] = "Zeno";
// p is an array of 5 char
p[0] = 'R';
// OK
}
```

A string literal is statically allocated so that it is safe to return one from a function. For example: const char* error_message(int i)

```
{
// ...
return "range error";
}
```

# Section 7.3.2

# String Literals

The memory holding "range error" will not go away after a call of error_message().

Whether two identical string literals are allocated as one array or as two is implementation-defined (§6.1). For example:

```
const char* p = "Heraclitus";
```