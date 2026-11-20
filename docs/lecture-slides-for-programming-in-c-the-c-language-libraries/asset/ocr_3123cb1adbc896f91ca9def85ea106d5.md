```
```cpp
double a = 2.14;
double b = 3.14;
double c = 42.0;
```
```

```
```cpp
// capture all objects by reference (i.e., a, b, and c)
[&](double x, double y){return a * x + b * y + c;}
```
```

```
```cpp
// capture all objects by value (i.e., a, b, and c)
[=](double x, double y){return a * x + b * y + c;}
```
```

```
```cpp
// capture all objects by value, except a
// which is captured by reference
[=,&a](double x, double y){return a * x + b * y + c;}
```
```

```
```cpp
// capture all objects by reference, except a
// which is captured by value
[&,a](double x, double y){return a * x + b * y + c;}
```
```