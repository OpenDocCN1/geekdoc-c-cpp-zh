```
auto i2 = narrow_cast<int>(d);
// may throw
}
```

ptg10564057

Depending on your use of floating-point numbers, it may be worthwhile to use a range test for floating-point conversions, rather than !=. That is easily done using specializations (§25.3.4.1) or type traits (§35.4.1).

# 11.5.1 Construction

The construction of a value of type T from a value e can be expressed by the notation T{e}

(§iso.8.5.4). For example:

```
auto d1 = double{2};
// d1==2.0
double d2 {double{2}/4};
// d1==0.5
```

Part of the attraction of the T{v} notation is that it will perform only “well-behaved” conversions.

For example:

# 300 Select Operations

# Chapter 11

```
void f(int);
```

```
void f(double);
```