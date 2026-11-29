
## Check for Being a Heap (Maximum Element First)

```cpp
bool is_heap (RandomAccessIterator beg, RandomAccessIterator end)
```

```cpp
bool is_heap (RandomAccessIterator beg, RandomAccessIterator end, BinaryPredicate op)
```

```cpp
RandomAccessIterator is_heap_until (RandomAccessIterator beg, RandomAccessIterator end)
```

```cpp
RandomAccessIterator is_heap_until (RandomAccessIterator beg, RandomAccessIterator end, BinaryPredicate op)
```

- is_heap() returns whether the elements in the range [beg,end) are a heap (see Section 11.9.4, page 604), which means that beg is (one of) the maximum element(s).

- is_heap_until() returns the position of the first element in the range [beg,end) that breaks the sorting as a heap (is larger than the first element) or end if none.

The first and third forms use operator < to compare elements. The second and fourth forms use the binary predicate op(elem1, elem2) which should return true if elem1 is "less than" elem2.

If the range is empty or has only one element, the algorithms return true and end, respectively.

Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.

- op should not modify the passed arguments.

- These algorithms are available since C++11.

- Complexity: linear (at most numElems-1 calls of < or op()).

The following demonstrates the use of these algorithms:

```cpp
// algo/isheap1.cpp
```

```cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
    vector<int> coll1 = { 9, 8, 7, 7, 7, 5, 4, 2, 1 };
    vector<int> coll2 = { 5, 3, 2, 1, 4, 7, 9, 8, 6 };
    PRINT_ELEMENTS(coll1,"coll1: ");
    PRINT_ELEMENTS(coll2,"coll2: ");
}
```

```cpp
// check whether the collections are heaps
cout << boolalpha << " coll1 is heap: "
     << is_heap (coll1.cbegin(), coll1.cend()) << endl;
cout << "coll2 is heap: "
     << is_heap (coll2.cbegin(), coll2.cend()) << endl;

// print the first element that is not a heap in coll2
auto pos = is_heap_until (coll2.cbegin(), coll2.cend());
if (pos != coll2.end()) {
    cout << "first non-heap element: " << *pos << endl;
}
```

The program has the following output:

```
coll1: 9 8 7 7 5 4 2 1
coll2: 5 3 2 1 4 7 9 8 6
coll1 is heap: true
coll2 is heap: false
first non-heap element: 4
```

## All, Any, or None

```cpp
bool all_of (InputIterator beg, InputIterator end, UnaryPredicate op)
bool any_of (InputIterator beg, InputIterator end, UnaryPredicate op)
bool none_of (InputIterator beg, InputIterator end, UnaryPredicate op)
```

- These algorithms return whether for all, any (at least one), or none of the elements in the range [beg,end), the unary predicate op(elem) yields true.
- If the range is empty, all_of() and none_of() return true, whereas any_of() returns false.
- Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
- op should not modify the passed arguments.
- These algorithms are available since C++11.
- Complexity: linear (at most numElems calls of op()).

The following demonstrates the use of these algorithms:

```cpp
// algo/anyallnone.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;
    vector<int>::iterator pos;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // define an object for the predicate (using a lambda)
    auto isEven = [] (int elem) {
                    return elem%2==0;
                  };

    // print whether all, any, or none of the elements are/is even
    cout << boolalpha << "all even? : "
         << all_of(coll.cbegin(), coll.cend(), isEven) << endl;
    cout << "any even? : "
         << any_of(coll.cbegin(), coll.cend(), isEven) << endl;
    cout << "none even? : "
         << none_of(coll.cbegin(), coll.cend(), isEven) << endl;
}
```

The program has the following output:

```
coll: 1 2 3 4 5 6 7 8 9
all even?: false
any even?: true
none even?: false
```

## 11.6 Modifying Algorithms

This section describes algorithms that modify the elements of a range. There are two ways to modify elements:

- 1. Modify them directly while iterating through a sequence.
- 2. Modify them while copying them from a source range to a destination range.

Several modifying algorithms provide both ways of modifying the elements of a range. In this case, the name of the latter uses the _copy suffix.

You can't use an associative or unordered container as a destination range, because the elements in these containers are constant. If you could, it would be possible to compromise the automatic sorting or the hash based position, respectively.

All algorithms that have a separate destination range return the position after the last copied element of that range.

### 11.6.1 Copying Elements

```cpp
OutputIterator copy (InputIterator sourceBeg, InputIterator sourceEnd,
    OutputIterator destBeg)
```

```cpp
OutputIterator copy_if (InputIterator sourceBeg, InputIterator sourceEnd,
    OutputIterator destBeg,
    UnaryPredicate op)
```

```cpp
OutputIterator copy_n (InputIterator sourceBeg,
    Size num,
    OutputIterator destBeg)
```

```cpp
BidirectionalIterator2 copy_backward (BidirectionalIterator1 sourceBeg,
    BidirectionalIterator1 sourceEnd,
    BidirectionalIterator2 destEnd)
```

- All algorithms copy all elements of a source range ([sourceBeg,sourceEnd) or num elements starting with sourceBeg) into the destination range starting with destBeg or ending with destEnd, respectively.
- They return the position after the last copied element in the destination range (the first element that is not overwritten).
- For copy(), destBeg should not be part of [sourceBeg,sourceEnd). For copy_if(), source and destination ranges should not overlap. For copy_backward(), destEnd should not be part of (sourceBeg,sourceEnd).

- copy() iterates forward through the sequence, whereas copy_backward() iterates backward. This difference matters only if the source and destination ranges overlap.

- To copy a subrange to the front, use copy(). Thus, for copy(), destBeg should have a position in front of sourceBeg.

- To copy a subrange to the back, use copy_backward(). Thus, for copy_backward(), destEnd should have a position after sourceEnd.

So, whenever the third argument is an element of the source range specified by the first two arguments, use the other algorithm. Note that switching to the other algorithm means that you switch from passing beginning of the destination range to passing the end. See page 559 for an example that demonstrates the differences.

- The caller must ensure that the destination range is big enough or that insert iterators are used.

- See Section 9.4.2, page 454, for the implementation of the copy() algorithm.

- Since C++11, if the source elements are no longer used, you should prefer move() over copy() and move_backward() over copy_backward() (see Section 11.6.2, page 561).

- Before C++11, no copy_if() and copy_n() algorithms were provided. To copy only those elements meeting a certain criterion, you had to use remove_copy_if() (see Section 11.7.1, page 577) with a negated predicate.

- Use reverse_copy() to reverse the order of the elements during the copy (see Section 11.8.1, page 583). Note that reverse_copy() may be slightly more efficient than using copy() with reverse iterators.

- To assign all elements of a container, use the assignment operator if the containers have the same type (see Section 8.4, page 406) or the assign() member function if the containers have different types (see Section 8.4, page 407).

- To remove elements while they are being copied, use remove_copy() and remove_copy_if() (see Section 11.7.1, page 577).

- To modify elements while they are being copied, use transform() (see Section 11.6.3, page 563) or replace_copy() (see Section 11.6.6, page 573).

- Use partition_copy() (see Section 11.8.6, page 594) to copy elements into two destination ranges: one fulfilling and one not fulfilling a predicate.

- Complexity: linear (numElems assignments).

The following example shows some simple calls of copy() (see Section 11.6.2, page 562, for a corresponding version using move() when possible):

```cpp
// algo/copy1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<string> coll1 = { "Hello", "this", "is", "an", "example" };
    list<string> coll2;
```
