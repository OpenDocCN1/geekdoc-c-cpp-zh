```
template <class inputItr1, class inputItr2,
class outputItr, class binaryPredicate>
outputItr set_intersection(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr destFirst,
binaryPredicate op);
```

Both forms create a sequence of sorted elements that are common to two sorted ranges,
first1..last1-1 and first2..last2-1. The created sequence is placed in the
container beginning at destFirst. Both forms return an iterator positioned one past
the last element copied at the destination range. The first form assumes that the elements
are in ascending order; the second form assumes that both ranges are sorted using the
operation specified by op. The elements in the source ranges are not modified.

Suppose that:

```
setA[5] = {2, 4, 5, 7, 8};
setB[7] = {1, 2, 3, 4, 5, 6, 7};
setC[5] = {2, 5, 8, 8, 15};
setD[6] = {1, 4, 4, 6, 7, 12};
setE[7] = {2, 3, 4, 4, 5, 6, 10};
```

Then:

```
AIntersectB = {2, 4, 5, 7}
AIntersectC = {2, 5, 8}
DIntersectE = {4, 4, 6}
```

Notice that because 8 appears only once in setA, 8 appears only once in AIntersectC,
even though 8 appears twice in setC. However, because 4 appears twice in both setD
and setE, 4 also appears twice in DIntersectE.

The algorithm set_union is used to find the elements that are contained in two ranges
of elements. This algorithm has two forms, as shown by the following prototypes:

```
template <class inputItr1, class inputItr2,
class outputItr>
outputItr set_union(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr destFirst);
```

```
template <class inputItr1, class inputItr2,
class outputItr, class binaryPredicate>
outputItr set_union(inputItr1 first1, inputItr1 last1,
inputItr2 first2, inputItr2 last2,
outputItr result,
binaryPredicate op);
```

Both forms create a sequence of sorted elements that appear in either two sorted ranges,
first1..last1-1 or first2..last2-1. The created sequence is placed in the
container beginning at destFirst. Both forms return an iterator positioned one past
the last element copied at the destination range. The first form assumes that the elements