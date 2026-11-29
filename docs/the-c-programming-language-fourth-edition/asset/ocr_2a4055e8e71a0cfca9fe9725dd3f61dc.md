Curiously enough, the same does not apply to nonmember functions. For example: int f();

```
// function
```

```
string f(int);
```

```
Result_of<decltype(&f)()> r1 = 7;
```

```
// error : no overload resolution for pointer to function
```

Unfortunately, we don't do overload resolution for pointers to functions, but why did I use Result_of in such a roundabout way, instead of:

```
Result_of<ff> r1 = 7;
```

```
// error : no argument specification,
```

```
// and ff is a function rather than a type
```

```
Result_of<ff()> r1 = 7;
```

```
// error : the argument to Result_of must be a type
```

```
Result_of<decltype(f)()> r2 = 7;
```

```
// error : decltype(f) is a function type
```

```
// rather than a pointer to function type
```

```
Result_of<decltype(f)*()> r3 = 7;
```

```
// OK: r3 is an int
```

Naturally, Result_of is usually found in templates where we can't easily look up the answer in the program text. For example:

```
template<typename F, typename A>
```