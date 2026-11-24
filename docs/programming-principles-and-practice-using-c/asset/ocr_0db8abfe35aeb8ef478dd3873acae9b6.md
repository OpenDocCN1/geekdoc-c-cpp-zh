```
```cpp
void ff()
{
    int a[] = { 1, 1, 1, 2, 2, 3, 4, 4, 4, 3, 3, 3, 5, 5, 5, 5, 1, 1, 1 };
    vector<int> v(a,a+sizeof(a)/sizeof(int));
    print_digits("all: ", v.begin(), v.end());

    vector<in>::iterator pp = unique(v.begin(),v.end());
    print_digits("head: ", v.begin(),pp);
    print_digits("tail: ",pp,v.end());

    pp=remove(v.begin(),pp,4);
    print_digits("head: ",v.begin(),pp);
    print_digits("tail: ",pp,v.end());
}
```
```

The resulting output is

```
all: 1112234443335555111
head: 1234351
tail: 443335555111
head: 123351
tail: 1443335555111
```

# B.5.3 Utility algorithms

Technically, these utility algorithms are also modifying sequence algorithms, but we thought it a good idea to list them separately, lest they get overlooked.

| Utility algorithms | |
|---|---|
| swap(x,y) | Swap x and y. |
| iter_swap(p,q) | Swap *p and *q. |
| swap_ranges(b,e,b2) | Swap the elements of [b:e) and [b2:b2+(e-b)). |
| fill(b,e,v) | Assign v to every element of [b:e). |
| fill_n(b,n,v) | Assign v to every element of [b:b+n). |
| generate(b,e,f) | Assign f() to every element of [b:e). |
| generate_n(b,n,f) | Assign f() to every element of [b:b+n). |
| uninitialized_fill(b,e,v) | Initialize all elements in [b:e) with v. |
| uninitialized_copy(b,e,out) | Initialize all elements of [out:out+(e-b)) with the corresponding element from [b:e). |