```
```cpp
int max(int, int);
double max(double, double);
```
```

```
```cpp
int i, j, k;
double a, b, c;
```
```

```
```cpp
// ...
k = max(i, j);
// best match on first argument: max(int, int)
// best match on second argument: max(int, int)
// best match: max(int, int)
// OK: calls max(int, int)
```
```

```
```cpp
c = max(a, b);
// best match on first argument: max(double, double)
// best match on second argument: max(double, double)
// best match: max(double, double)
// OK: calls max(double, double)
```
```

```
```cpp
c = max(i, b);
// best match on first argument: max(int, int)
// best match on second argument: max(double, double)
// best match: empty set
// ERROR: ambiguous function call
```
```