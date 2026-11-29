Reference to the ith element of c; unchecked access;
not for lists or associative containers

```
c.at(i)
```

Reference to the ith element of c; throw an out_of_range if i is out of range; not for lists or associative containers

```
c[k]
```

Reference to the element with key k of c; insert (k, mapped_type{}) if not found; for map and unordered_map only

```
c.at(k)
```

Reference to the ith element of c; throw an out_of_range if k is not found; for map and unordered_map only

Some implementations – especially debug versions – always do range checking, but you cannot portably rely on that for correctness or on the absence of checking for performance. Where such issues are important, examine your implementations.

The associative containers map and unordered_map have [] and at() that take arguments of the key type, rather than positions (§31.4.3).

# 31.3.6 Stack Operations

The standard vector, deque, and list (but not forward_list or the associative containers) provide efficient operations at the end (back) of their sequence of elements:

# Stack Operations

```
c.push_back(x)
```

Add x to c (using copy or move) after the last element