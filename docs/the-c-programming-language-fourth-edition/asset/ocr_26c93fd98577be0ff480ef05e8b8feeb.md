# 36.3.3 Fundamental Operations

A basic_string offers comparisons, control of size and capacity, and access operations.

# basic_string<C,Tr,A> Comparisons (§iso.21.4.8)

s or s2 but not both can be a C-style string

```
s==s2
```

Is s equal to s2? compares character values using traits_type s!=s2 !(s==s2)

```
s<s2
```

Is s lexicographically before s2?

```
s<=s2
```

Is s lexicographically before or equal to s2?

```
s>s2
```

Is s lexicographically after s2?

```
s>=s2
```

Is s lexicographically after or equal to s2?

For more comparison operations, see §36.3.8.

The size and capacity mechanisms for basic_string are the same as those for vector (§31.3.3): ptg10564057

# basic_string<C,Tr,A> Size and Capacity (§iso.21.4.4)

```
n=s.size()
```