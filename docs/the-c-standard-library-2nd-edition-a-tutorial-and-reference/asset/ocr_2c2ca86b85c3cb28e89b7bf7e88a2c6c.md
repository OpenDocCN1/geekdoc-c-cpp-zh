# 11.11.2 Converting Relative and Absolute Values

The following two algorithms enable you to convert a sequence of relative values into a sequence of absolute values, and vice versa.

# Converting Relative Values into Absolute Values

```
OutputIterator
partial_sum (InputIterator sourceBeg, InputIterator sourceEnd,
OutputIterator destBeg)
```

```
OutputIterator
partial_sum (InputIterator sourceBeg, InputIterator sourceEnd,
OutputIterator destBeg, BinaryFunc op)
```

+   • The first form computes the partial sum for each element in the source range [sourceBeg, sourceEnd) and writes each result to the destination range starting with destBeg.

+   • The second form calls op for each element in the source range [sourceBeg, sourceEnd) combined with all previous values and writes each result to the destination range starting with destBeg.

+   • Thus, for the values
+   a1 a2 a3 ...
+   they compute either
+   a1, a1 + a2, a1 + a2 + a3, ...
+   or
+   a1, a1 op a2, a1 op a2 op a3, ...
+   respectively.

+   • Both forms return the position after the last written value in the destination range (the first element that is not overwritten).

+   • The first form is equivalent to the conversion of a sequence of relative values into a sequence of absolute values. In this regard, algorithm partial_sum() is the complement of algorithm adjacent_difference() (see page 628).

+   • The source and destination ranges may be identical.

+   • The caller must ensure that the destination range is big enough or that insert iterators are used.

+   • op should not modify the passed arguments.

+   • Complexity: linear (numElems calls of operator+ or op(), respectively).

The following program demonstrates some examples of using partial_sum():

```
// algo/partialsum1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;
```