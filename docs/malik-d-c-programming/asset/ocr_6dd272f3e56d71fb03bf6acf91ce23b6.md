# Sample Run:

```
Line 12: setA = 2 4 5 7 8
Line 15: setB = 1 2 3 4 5 6 7
Line 18: setC = 2 5 8 8 15
Line 21: setD = 1 4 4 6 7 12
Line 25: Set AunionB: 1 2 3 4 5 6 7 8
Line 29: Set AunionC: 2 4 5 7 8 8 15
Line 33: Set BunionD: 1 2 3 4 4 5 6 7 12
Line 37: Set AintersectB: 2 4 5 7
Line 41: Set AintersectC: 2 5 8
```

The preceding output is self-explanatory. The details are left as an exercise for you.

The algorithm `set_difference` is used to find the elements in one range of elements that do not appear in another range of elements. This algorithm has two forms, as shown by the following prototypes:

```
template <class InputIt1, class InputIt2,
class outputIt>
outputIt set_difference(InputIt1 first1, InputIt1 last1,
inputIt2 first2, inputIt2 last2,
outputIt destFirst);
```

```
template <class InputIt1, class InputIt2,
class OutputIt, class BinaryPredicate>
outputIt set_difference(InputIt1 first1, inputIt1 last1,
inputIt2 first2, inputIt2 last2,
outputIt destFirst,
binaryPredicate op);
```

Both forms create a sequence of sorted elements that are in the sorted range `first1...last1` but not in the sorted range `first2...last2-1`. The created sequence is placed in the container beginning with `destFirst`. Both forms return an iterator positioned one past the last element copied at the destination range. The first form assumes that the elements are in ascending order. The second form assumes that both ranges are sorted using the operation specified by `op`. The elements in the source ranges are not modified.

Suppose that:

```
setA = (2, 4, 5, 7, 8)
setC = (1, 5, 6, 8, 15)
setD = (2, 5, 5, 6, 9)
setE = (1, 5, 7, 9, 12)
```

Then:

```
AdifferenceC = (2, 4, 7)
DdifferenceE = (2, 5, 6)
```

Because 5 appears twice in `setD` but only once in `setE`, 5 appears once in `DdifferenceE`.