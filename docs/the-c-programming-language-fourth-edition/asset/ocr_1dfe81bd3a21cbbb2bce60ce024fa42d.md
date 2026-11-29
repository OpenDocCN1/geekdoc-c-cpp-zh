```
// OK: v1 now has one element (with the value 9)
```

```
f({9}); // OK: f is called with the list {9}
```

```
}
```

Obviously, the results are dramatically different.

This example was carefully crafted to give an example of the most confusing cases. Note that the apparent ambiguities (in the eyes of the human reader but not the compiler) do not emerge for longer lists. For example:

```
vector<double> v1 {7,8,9};
```

```
// OK: v1 has three elements with values {7,8,9}
```

```
vector<double> v2 = {9,8,7};
```

```
// OK: v2 has three elements with values {9,8,7}
```

500

# Construction, Cleanup, Copy, and Move

# Chapter 17

```
void f(const vector<double>&);
```

```
void g()
```

```
{
```

```
v1 = {9,10,11};
```

```
// OK: v1 now has three elements with values {9,10,11}
```

```
f({9,8,7,6,5,4}); // OK: f is called with the list {9,8,7,6,5,4}
```