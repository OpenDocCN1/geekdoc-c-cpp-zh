Sort enough of [b:e) to copy the first e2–b2 elements into [b2:e2), using f for comparison;

p is the smaller of b2 and b2+(e–b)

```
is_sorted(b,e)
```

Is [b:e) sorted?

```
is_sorted(b,e,f)
```

Is [b:e) sorted, using f for comparison?

```
p=is_sorted_until(b,e)
```

p points to the first element in [b:e) that is not in order

p=is_sorted_until(b,e,f) p points to the first element in [b:e) that is not in order, using f for comparison

```
nth_element(b,n,e)
```

*n is in the position it would be in if [b:e) was sorted; elements in [b:n) are <= *n and *n <= elements in [n:e) nth_element(b,n,e,f)

*n is in the position it would be in if [b:e) was sorted; elements in [b:n) are <= *n and *n <= elements in [n:e), using f for comparison

The sort() algorithms require random-access iterators (§33.1.2).

Despite its name, is_sorted_until() returns an iterator, rather than a bool.

The standard list (§31.3) does not provide random-access iterators, so lists should be sorted ptg10564057

using the specific list operations (§31.4.2) or by copying their elements into a vector, sorting that vector, and then copying the elements back into the list:

```
template<typename List>
```