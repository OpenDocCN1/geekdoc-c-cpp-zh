```
match_results m {};
```

Default constructor: use allocator_type{}

```
match_results m {a};
```

Use allocator a; explicit

```
match_results m {m2};
```

Copy and move constructor

```
m2=m
```

Copy assignment

```
m2=move(m)
```

Move assignment

```
m.~match_results()
```

Destructor: release all resources

```
m.ready()
```

Does m hold a complete match?

```
n=m.size()
```

n-1 is the number of subexpressions in m; n==0 if there was no match

```
n=m.max_size()
```

n is the largest possible number of sub_matches for m

```
m.empty() m.size()==0?
```

r=m[i] r is a const reference to the ith sub_match of m; m[0] represents the complete match;