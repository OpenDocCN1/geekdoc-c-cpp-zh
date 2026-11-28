
// algo/nthelement1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
  deque<int> coll;

  INSERT_ELEMENTS(coll,3,7);
  INSERT_ELEMENTS(coll,2,6);
  INSERT_ELEMENTS(coll,1,5);
  PRINT_ELEMENTS(coll);

  // extract the four lowest elements
  nth_element (coll.begin(),            // beginning of range
               coll.begin()+3,          // element that should be sorted correctly
               coll.end());             // end of range

  // print them
  cout << "the four lowest elements are: ";
  copy (coll.cbegin(), coll.cbegin()+4,
        ostream_iterator<int>(cout, " "));
  cout << endl;

  // extract the four highest elements
  nth_element (coll.begin(),            // beginning of range
               coll.end()-4,            // element that should be sorted correctly
               coll.end());             // end of range

  // print them
  cout << "the four highest elements are: ";
  copy (coll.end()-4, coll.end(),
        ostream_iterator<int>(cout, " "));
  cout << endl;

  // extract the four highest elements (second version)
  nth_element (coll.begin(),            // beginning of range
               coll.begin()+3,          // element that should be sorted correctly
               coll.end(),              // end of range
               greater<int>());         // sorting criterion

  // print them
  cout << "the four highest elements are: ";
  copy (coll.cbegin(), coll.cbegin()+4,
        ostream_iterator<int>(cout, " "));
  cout << endl;
}

The program has the following output:

3 4 5 6 7 2 3 4 5 6 1 2 3 4 5
the four lowest elements are: 2 1 2 3
the four highest elements are: 5 6 7 6
the four highest elements are: 6 7 6 5

## 11.9.4 Heap Algorithms

In the context of sorting, a *heap* is used as a particular way to sort elements. It is used by heapsort. A heap can be considered a binary tree that is implemented as a sequential collection. Heaps have two properties:

- The first element is always (one of) the largest.
- You can add or remove an element in logarithmic time.

A heap is the ideal way to implement a priority queue: a queue that sorts its elements automatically so that the "next" element is always (one of) the largest. Therefore, the heap algorithms are used by the priority-queue container (see Section 12.3, page 641). The STL provides four algorithms to handle a heap:

- make_heap() converts a range of elements into a heap.
- push_heap() adds one element to the heap.
- pop_heap() removes the next element from the heap.
- sort_heap() converts the heap into a sorted collection, after which it is no longer a heap.

In addition, since C++11, is_heap() and is_heap_until() are provided to check whether a collection is a heap or to return the first element that breaks the property of a collection to be a heap (see Section 11.5.5, page 554).

As usual, you can pass a binary predicate as the sorting criterion. The default sorting criterion is operator <.

## Heap Algorithms in Detail

```cpp
void
make_heap (RandomAccessIterator beg, RandomAccessIterator end)

void
make_heap (RandomAccessIterator beg, RandomAccessIterator end,
       BinaryPredicate op)
```

- Both forms convert the elements in the range [beg,end) into a heap.
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1,elem2)
- You need these functions only to start processing a heap for more than one element (one element automatically is a heap).
- Complexity: linear (at most, 3*numElems comparisons).

```cpp
void
push_heap (RandomAccessIterator beg, RandomAccessIterator end)
```

```cpp
void
push_heap (RandomAccessIterator beg, RandomAccessIterator end,
BinaryPredicate op)
```

- Both forms add the last element that is in front of end to the existing heap in the range [beg,end-1) so that the whole range [beg,end) becomes a heap.
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1,elem2)
- The caller has to ensure that, on entry, the elements in the range [beg,end-1) are a heap (according to the same sorting criterion) and that the new element immediately follows these elements.
- Complexity: logarithmic (at most, log(numElems) comparisons).

```cpp
void
pop_heap (RandomAccessIterator beg, RandomAccessIterator end)
```

```cpp
void
pop_heap (RandomAccessIterator beg, RandomAccessIterator end,
BinaryPredicate op)
```

- Both forms move the highest element of the heap [beg,end), which is the first element, to the last position and create a new heap from the remaining elements in the range [beg,end-1).
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1,elem2)
- The caller has to ensure that, on entry, the elements in the range [beg,end) are a heap (according to the same sorting criterion).
- Complexity: logarithmic (at most, 2*log(numElems) comparisons).

```cpp
void
sort_heap (RandomAccessIterator beg, RandomAccessIterator end)
```

```cpp
void
sort_heap (RandomAccessIterator beg, RandomAccessIterator end,
BinaryPredicate op)
```

- Both forms convert the heap [beg,end) into a sorted sequence.
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1,elem2)
- Note that after this call, the range is no longer a heap.
- The caller has to ensure that, on entry, the elements in the range [beg,end) are a heap (according to the same sorting criterion).
- Complexity: n-log n (at most, numElems*log(numElems) comparisons).

## Example Using Heaps

The following program demonstrates how to use the different heap algorithms:

```cpp
// algo/heap1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,3,7);
    INSERT_ELEMENTS(coll,5,9);
    INSERT_ELEMENTS(coll,1,4);

    PRINT_ELEMENTS (coll, "on entry:  ");

    // convert collection into a heap
    make_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after make_heap(): ");

    // pop next element out of the heap
    pop_heap (coll.begin(), coll.end());
    coll.pop_back();

    PRINT_ELEMENTS (coll, "after pop_heap(): ");

    // push new element into the heap
    coll.push_back (17);
    push_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after push_heap(): ");

    // convert heap into a sorted collection
    // - NOTE: after the call it is no longer a heap
    sort_heap (coll.begin(), coll.end());

    PRINT_ELEMENTS (coll, "after sort_heap(): ");
}
```

The program has the following output:

```
on entry:        3 4 5 6 7 5 6 7 8 9 1 2 3 4
after make_heap(): 9 8 6 7 5 5 3 6 4 1 2 3 4
after pop_heap():  8 7 6 7 4 5 5 3 6 4 1 2 3
after push_heap(): 17 7 8 7 4 5 6 3 6 4 1 2 3 5
after sort_heap(): 1 2 3 3 4 4 5 5 6 6 7 7 8 17
```

After make_heap(), the elements are sorted as a heap:

9 8 6 7 7 5 5 3 6 4 1 2 3 4

Transform the elements into a binary tree, and you'll see that the value of each node is less than or equal to its parent node (Figure 11.1). Both push_heap() and pop_heap() change the elements so that the invariant of this binary tree structure — each node not greater than its parent node — remains stable.

![](img/8a9501e41ef5a1a81950dd243b7e272b_635_0.png)

Figure 11.1. Elements of a Heap as a Binary Tree

## 11.10 Sorted-Range Algorithms

Sorted-range algorithms require that the source ranges have the elements sorted according to their sorting criterion. These algorithms may have significantly better performance than similar algorithms for unsorted ranges (usually logarithmic instead of linear complexity). You can use these algorithms with iterators that are not random-access iterators. However, in this case, the algorithms have linear complexity because they have to step through the sequence element-by-element. Nevertheless, the number of comparisons may still have logarithmic complexity.

According to the standard, calling these algorithms for sequences that are not sorted on entry results in undefined behavior. However, for most implementations, calling these algorithms also works for unsorted sequences. Nevertheless, to rely on this fact is not portable.

Associative and unordered containers provide special member functions for some of the searching algorithms presented here. When searching for a special value or key, you should use them.

### 11.10.1 Searching Elements

The following algorithms search certain values in sorted ranges.

#### Checking Whether One Element Is Present

```cpp
bool binary_search (ForwardIterator beg, ForwardIterator end, const T& value)
```

```cpp
bool binary_search (ForwardIterator beg, ForwardIterator end, const T& value,
                     BinaryPredicate op)
```

- Both forms return whether the sorted range [beg,end) contains an element equal to value.
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1,elem2)
- To obtain the position of an element for which you are searching, use lower_bound(), upper_bound(), or equal_range() (see pages 611 and 613).
- The caller has to ensure that the ranges are sorted according to the sorting criterion on entry.
- Complexity: logarithmic for random-access iterators, linear otherwise (at most, log(numElems) + 2 comparisons; but for other than random-access iterators, the number of operations to step through the elements is linear, making the total complexity linear).

The following program demonstrates how to use binary_search():

```cpp
// algo/binarysearch1.cpp

#include "algostuff.hpp"
using namespace std;
```
