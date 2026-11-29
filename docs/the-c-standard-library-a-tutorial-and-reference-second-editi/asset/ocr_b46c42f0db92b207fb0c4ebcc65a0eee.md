# 11.6.2 Moving Elements

```
OutputIterator
move (InputIterator sourceBeg, InputIterator sourceEnd,
      OutputIterator destBeg)
```

```
BidirectionalIterator2
move_backward (BidirectionalIterator1 sourceBeg,
               BidirectionalIterator1 sourceEnd,
               BidirectionalIterator2 destEnd)
```

+   - Both algorithms move all elements of the source range `[sourceBeg,sourceEnd)` into the destination range starting with `destBeg` or ending with `destEnd`, respectively.

+   - Call for each element:
+     `*destElem++ = std::move(*sourceElem);`

Thus, if the element type provides move semantics, the value of the source elements becomes undefined, so the source element should no longer be used except to reinitialize or assign a new value to it. Otherwise, the elements are copied as with `copy()` or `copy_backward()` (see Section 11.6.1, page 557).

+   - They return the position after the last copied element in the destination range (the first element that is not overwritten).

+   - For `move()`, `destBeg` should not be part of `[sourceBeg,sourceEnd)`. For `move_backward()`, `destEnd` should not be part of `[sourceBeg,sourceEnd)`.

`move()` iterates forward through the sequence, whereas `move_backward()` iterates backward. This difference matters only if the source and destination ranges overlap.

+   - To move a subrange to the front, use `move()`. Thus, for `move()`, `destBeg` should have a position in front of `sourceBeg`.

+   - To move a subrange to the back, use `move_backward()`. Thus, for `move_backward()`, `destEnd` should have a position after `sourceEnd`.

So, whenever the third argument is an element of the source range specified by the first two arguments, use the other argument. Note that switching to the other algorithm means that you switch from passing the beginning of the destination range to passing the end. See Section 11.6.1, page 559, for an example that demonstrates the differences for the corresponding copy algorithms.

+   - The caller must ensure that the destination range is big enough or that insert iterators are used.

+   - These algorithms are available since C++11.

+   - Complexity: linear (`numElems` move assignments).

The following documentation demonstrates some simple calls of `move()`. It is the improved example of `algo/copy1.cpp` (see Section 11.6.1, page 558), using `move()` instead of `copy()` whenever possible: