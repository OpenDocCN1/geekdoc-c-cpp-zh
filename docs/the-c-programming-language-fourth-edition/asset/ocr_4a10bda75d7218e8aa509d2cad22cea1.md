If lower\_bound(first,last,k) doesn’t find k, it returns an iterator to the first element with a key greater than k, or last if no such greater element exists. This way of reporting failure is also used by upper\_bound() and equal\_range(). This means that we can use these algorithms to determine where to insert a new element into a sorted sequence so that the sequence remains sorted: just insert before the second of the returned pair.

Curiously enough, the binary search algorithms do not require random-access iterators: a forward iterator suffices.

ptg10564057

# 32.6.2 merge()

The merge algorithms combine two ordered (sorted) sequences into one: The merge Family (§iso.25.4.4)

```
p=merge(b,e ,b2,e2,out)
```

Merge two sorted sequences [b2:e2) and [b:e) into [out:p) p=merge(b,e ,b2,e2,out,f)

Merge two sorted sequences [b2:e2) and [b:e) into [out, out+p), using f as the comparison

```
inplace\_merge(b,m,e)
```

Merge two sorted subsequences [b:m) and [m:e) into a sorted sequence [b:e)

```
inplace\_merge(b,m,e ,f)
```

Merge two sorted subsequences [b:m) and [m:e) into a sorted sequence [b:e), using f as the comparison The merge() algorithm can take different kinds of sequences and elements of different types. For example:

# Section 32.6.2