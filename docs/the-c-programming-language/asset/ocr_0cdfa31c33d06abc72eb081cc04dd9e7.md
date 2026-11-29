```
```cpp
vector<string> vs = {"Helsinki","Copenhagen","Oslo","Stockholm"};
vector<char> vcs = {"Helsinki","Copenhagen","Oslo","Stockholm"};

void use()
{
    sort(vs); // I have defined a range version of sort()
    sort(vcs);

    for (auto& x : vs)
        cout << x << ' ';
    cout << '\n';
    for (auto& x : vcs)
        cout << x << ' ';
}
```
```

This prints:

```
```
Copenhagen Helsinki Stockholm Oslo
Helsinki Copenhagen Oslo Stockholm
```
```

Naively, we might have expected the same output from both `vectors`. However, to sort C-style strings by string value rather than by address we need a proper sort predicate. For example:

```
```cpp
sort(vcs, [](const char* p, const char* q){ return strcmp(p,q)<0; });
```
```

The standard-library function `strcmp()` is described in §43.4.

Note that I did not have to supply a `==` to sort C-style strings. To simplify the user interface, the standard library uses `!(x<y||y<x)` rather than `x==y` to compare elements (§31.2.2.2).

# 32.6.1 Binary Search

The `binary_search()` family of algorithms provide binary searches of ordered (sorted) sequences:

| Binary Search (§iso.25.4.3) | |
|---|---|
| `p=lower_bound(b,e,v)` | p points to the first occurrence of v in [b:e) |
| `p=lower_bound(b,e,v,f)` | p points to the first occurrence of v in [b:e), using f for comparison |
| `p=upper_bound(b,e,v)` | p points to the first value larger than v in [b:e) |
| `p=upper_bound(b,e,v,f)` | p points to the first value larger than v in [b:e), using f for comparison |
| `binary_search(b,e,v)` | Is v in the sorted sequence [b:e)? |
| `binary_search(b,e,v,f)` | Is v in the sorted sequence [b:e), using f for comparison? |
| `pair(p1,p2)=equal_range(b,e,v)` | [p1:p2) is the subsequence of [b:e) with the value v; basically, a binary search for v |
| `pair(p1,p2)=equal_range(b,e,v,f)` | [p1:p2) is the subsequence of [b:e) with the value v, using f for comparison; basically, a binary search for v |

A sequential search such as `find()` (§32.4) is terribly inefficient for large sequences, but it is about the best we can do without sorting or hashing (§31.4.3.2). Once a sequence is sorted, however, we can use a binary search to determine whether a value is in a sequence. For example: