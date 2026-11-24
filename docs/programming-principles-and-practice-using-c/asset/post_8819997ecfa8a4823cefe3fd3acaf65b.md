

| Signature | Description |
|---|---|
| `pair(p1,p2)=equal_range(b,e,v,f)` | `[p1,p2) is the subsequence of [b:e) with the value v using f for comparison; basically, a binary search for v.` |
| `p=merge(b,e,b2,e2,out)` | `Merge two sorted sequences [b2:e2) and [b:e) into [out:p).` |
| `p=merge(b,e,b2,e2,out,f)` | `Merge two sorted sequences [b2:e2) and [b:e) into [out:out+p) using f as the comparison.` |
| `inplace_merge(b,m,e)` | `Merge two sorted subsequences [b:m) and [m:e) into a sorted sequence [b:e).` |
| `inplace_merge(b,m,e,f)` | `Merge two sorted subsequences [b:m) and [m:e) into a sorted sequence [b:e) using f as the comparison.` |
| `p=partition(b,e,f)` | `Place elements for which f(*p) in [b:p) and other elements in [p:e).` |
| `p=stable_partition(b,e,f)` | `Place elements for which f(*p) in [b:p) and other elements in [p:e), preserving relative order.` |

For example:

```
vector<int> v;
list<double> lst;
v.push_back(3); v.push_back(1);
v.push_back(4); v.push_back(2);
lst.push_back(0.5); lst.push_back(1.5);
lst.push_back(2); lst.push_back(2.5); // lst is in order
sort(v.begin(),v.end()); // put v in order
vector<double> v2;
merge(v.begin(),v.end(),lst.begin(),lst.end(),back_inserter(v2));
for (int i = 0; i<v2.size(); ++i) cout << v2[i] << " ";
```

For inserters, see §B.6.1. The output is

0.5, 1, 1.5, 2, 2, 2.5, 3, 4,

The equal_range, lower_bound, and upper_bound algorithms are used just like their equivalents for associative containers; see §B.4.10.

### B.5.5 Set algorithms

These algorithms treat a sequence as a set of elements and provide the basic set operations. The input sequences are supposed to be sorted and the output sequences are also sorted:

| Signature | Description |
|---|---|
| `includes(b,e,b2,e2)` | Are all elements of [b2:e2) also in [b:e)? |
| `includes(b,e,b2,e2,f)` | Are all elements of [b2:e2) also in [b:e) using f for comparison? |
| `p=set_union(b,e,b2,e2,out)` | Construct a sorted sequence [out:p) of elements that are in either [b:e) or [b2:e2). |
| `p=set_union(b,e,b2,e2,out,f)` | Construct a sorted sequence [out:p) of elements that are in either [b:e) or [b2:e2) using f for comparison. |
| `p=set_intersection(b,e,b2,e2,out)` | Construct a sorted sequence [out:p) of elements that are in both [b:e) and [b2:e2). |
| `p=set_intersection(b,e,b2,e2,out,f)` | Construct a sorted sequence [out:p) of elements that are in both [b:e) and [b2:e2) using f for comparison. |
| `p=set_difference(b,e,b2,e2,out)` | Construct a sorted sequence [out:p) of elements that are in [b:e) but not in [b2:e2). |
| `p=set_difference(b,e,b2,e2,out,f)` | Construct a sorted sequence [out:p) of elements that are in [b:e) but not in [b2:e2) using f for comparison. |
| `p=set_symmetric_difference(b,e,b2,e2,out)` | Construct a sorted sequence [out:p) of elements that are in [b:e) or [b2:e2) but not in both. |
| `p=set_symmetric_difference(b,e,b2,e2,out,f)` | Construct a sorted sequence [out:p) of elements that are in [b:e) or [b2:e2) but not in both using f for comparison. |

### B.5.6 Heaps

A heap is a data structure that keeps the element with highest value first. The heap algorithms allow a programmer to treat a random-access sequence as a heap:

### Heap operations

| Signature | Description |
|---|---|
| `make_heap(b,e)` | Make sequence ready to be used as a heap. |
| `make_heap(b,e,f)` | Make sequence ready to be used as a heap, using f for comparison. |
| `push_heap(b,e)` | Add element to heap (in its proper place). |
| `push_heap(b,e,f)` | Add element to heap, using f for comparison. |
| `pop_heap(b,e)` | Remove largest (first) element from heap. |
| `pop_heap(b,e,f)` | Remove element from heap, using f for comparison. |
| `sort_heap(b,e)` | Sort the heap. |
| `sort_heap(b,e,f)` | Sort the heap, using f for comparison. |

The point of a heap is to provide fast addition of elements and fast access to the element with the highest value. The main use of heaps is to implement priority queues.

### B.5.7 Permutations

Permutations are used to generate combinations of elements of a sequence. For example, the permutations of abc are abc, acb, bac, bca, cab, and cba.

| Function | Description |
|---|---|
| `x=next_permutation(b,e)` | Make [b:e) the next permutation in lexicographical order. |
| `x=next_permutation(b,e,f)` | Make [b:e) the next permutation in lexicographical order, using f for comparison. |
| `x=prev_permutation(b,e)` | Make [b:e) the previous permutation in lexicographical order. |
| `x=prev_permutation(b,e,f)` | Make [b:e) the previous permutation in lexicographical order, using f for comparison. |

The return value (x) for next_permutation is false if [b:e) already contains the last permutation (cba in the example); in that case, it returns the first permutation (abc in the example). The return value for prev_permutation is false if [b:e) already contains the first permutation (abc in the example); in that case, it returns the last permutation (cba in the example).

### B.5.8 min and max

Value comparisons are useful in many contexts:

| Function | Description |
|---|---|
| `x=max(a,b)` | x is the larger of a and b. |
| `x=max(a,b,f)` | x is the larger of a and b using f for comparison. |
| `x=min(a,b)` | x is the smaller of a and b. |
| `x=min(a,b,f)` | x is the smaller of a and b using f for comparison. |
| `p=max_element(b,e)` | p points to the largest element of [b:e). |
| `p=max_element(b,e,f)` | p points to the largest element of [b:e) using f for the element comparison. |
| `p=min_element(b,e)` | p points to the smallest element of [b:e). |
| `p=min_element(b,e,f)` | p points to the smallest element of [b:e) using f for the element comparison. |
| `lexicographical_compare(b,e,b2,e2)` | Is [b:e)<[b2:e2)? |
| `lexicographical_compare(b,e,b2,e2,f)` | Is [b:e)<[b2:e2), using f for the element comparison? |

## B.6 STL utilities

The standard library provides a few facilities for making it easier to use standard library algorithms.

### B.6.1 Inserters

Producing output through an iterator into a container implies that elements pointed to by the iterator and following it can be overwritten. This also implies the possibility of overflow and consequent memory corruption. For example:

```
void f(vector<int>& vi)
{
    fill_n(vi.begin(), 200, 7); // assign 7 to vi[0]..[199]
}
```

If vi has fewer than 200 elements, we are in trouble.

In <iterator>, the standard library provides three iterators to deal with this problem by adding (inserting) elements to a container rather than overwriting old elements. Three functions are provided for generating those inserting iterators:

| Inserters | |
|---|---|
| `r=back_inserter(c)` | `*r=x` causes a `c.push_back(x)`. |
| `r=front_inserter(c)` | `*r=x` causes a `c.push_front(x)`. |
| `r=inserter(c,p)` | `*r=x` causes a `c.insert(p,x)`. |

For inserter(c,p), p must be a valid iterator for the container c. Naturally, a container grows by one element each time a value is written to it through an insert iterator. When written to, an inserter inserts a new element into a sequence using push_back(x), c.push_front(), or insert() rather than overwriting an existing element. For example:

```
void g(vector<int>& vi)
{
    fill_n(back_inserter(vi), 200,7); // add 200 7s to the end of vi
}
```

### B.6.2 Function objects

Many of the standard algorithms take function objects (or functions) as arguments to control the way they work. Common uses are comparison criteria, predicates (functions returning bool), and arithmetic operations. In <functional>, the standard library supplies a few common function objects.

| Predicates | |
|---|---|
| `p=equal_to<T>()` | p(x,y) means x==y when x and y are of type T. |
| `p=not_equal_to<T>()` | p(x,y) means x!=y when x and y are of type T. |
| `p=greater<T>()` | p(x,y) means x>y when x and y are of type T. |
| `p=less<T>()` | p(x,y) means x<y when x and y are of type T. |
| `p=greater_equal<T>()` | p(x,y) means x>=y when x and y are of type T. |
| `p=less_equal<T>()` | p(x,y) means x<=y when x and y are of type T. |
| `p=logical_and<T>()` | p(x,y) means x&&y when x and y are of type T. |
| `p=logical_or<T>()` | p(x,y) means x||y when x and y are of type T. |
| `p=logical_not<T>()` | p(x) means !x when x is of type T. |

For example:

