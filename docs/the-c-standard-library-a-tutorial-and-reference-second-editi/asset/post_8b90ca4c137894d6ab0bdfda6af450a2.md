
- Both forms convert the elements in the range [beg,end) into a heap.
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1, elem2)
- You need these functions only to start processing a heap for more than one element (one element automatically is a heap).
- Complexity: linear (at most, 3*numElems comparisons).

```cpp
void push_heap (RandomAccessIterator beg, RandomAccessIterator end)
void push_heap (RandomAccessIterator beg, RandomAccessIterator end,
                 BinaryPredicate op)
```

- Both forms add the last element that is in front of end to the existing heap in the range [beg,end-1) so that the whole range [beg,end) becomes a heap.
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1, elem2)
- The caller has to ensure that, on entry, the elements in the range [beg,end-1) are a heap (according to the same sorting criterion) and that the new element immediately follows these elements.
- Complexity: logarithmic (at most, log(numElems) comparisons).

```cpp
void pop_heap (RandomAccessIterator beg, RandomAccessIterator end)
void pop_heap (RandomAccessIterator beg, RandomAccessIterator end,
               BinaryPredicate op)
```

- Both forms move the highest element of the heap [beg,end), which is the first element, to the last position and create a new heap from the remaining elements in the range [beg,end-1).
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1, elem2)
- The caller has to ensure that, on entry, the elements in the range (beg,end) are a heap (according to the same sorting criterion).
- Complexity: logarithmic (at most, 2*log(numElems) comparisons).

```cpp
void sort_heap (RandomAccessIterator beg, RandomAccessIterator end)
void sort_heap (RandomAccessIterator beg, RandomAccessIterator end,
                BinaryPredicate op)
```

- Both forms convert the heap [beg,end) into a sorted sequence.
- op is an optional binary predicate to be used as the sorting criterion: op(elem1,elem2)
- Note that after this call, the range is no longer a heap.
- The caller has to ensure that, on entry, the elements in the range [beg,end) are a heap (according to the same sorting criterion).
- Complexity: n·log·n (at most, numElems*log(numElems) comparisons).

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

    PRINT_ELEMENTS (coll, "on entry:     ");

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
}
```

```cpp
// convert heap into a sorted collection
// NOTE: after the call it is no longer a heap
sort_heap (coll.begin(), coll.end());

PRINT_ELEMENTS (coll, "after sort_heap(): ");
}
```

The program has the following output:

```
on entry:   3 4 5 6 7 5 6 7 8 9 1 2 3 4
after make_heap(): 9 8 6 7 7 5 5 3 6 4 1 2 3 4
after pop_heap():  8 7 6 7 4 5 5 3 6 4 1 2 3
after push_heap(): 17 7 8 7 4 5 5 6 3 6 4 1 2 3 5
after sort_heap():  1 2 3 3 4 4 5 5 6 6 7 7 8 17
```

After make_heap(), the elements are sorted as a heap:

Transform the elements into a binary tree, and you'll see that the value of each node is less than or equal to its parent node (Figure 11.1). Both push_heap() and pop_heap() change the elements so that the invariant of this binary tree structure — each node not greater than its parent node — remains stable.

![](img/12dcf0d57e9ed461434b4913ccb9487f_619_0.png)

## Figure 11.1. Elements of a Heap as a Binary Tree

## 11.10 Sorted-Range Algorithms

Sorted-range algorithms require that the source ranges have the elements sorted according to their sorting criterion. These algorithms may have significantly better performance than similar algorithms for unsorted ranges (usually logarithmic instead of linear complexity). You can use these algorithms with iterators that are not random-access iterators. However, in this case, the algorithms have linear complexity because they have to step through the sequence element-by-element. Nevertheless, the number of comparisons may still have logarithmic complexity.

According to the standard, calling these algorithms for sequences that are not sorted on entry results in undefined behavior. However, for most implementations, calling these algorithms also works for unsorted sequences. Nevertheless, to rely on this fact is not portable.

Associative and unordered containers provide special member functions for some of the searching algorithms presented here. When searching for a special value or key, you should use them.

### 11.10.1 Searching Elements

The following algorithms search certain values in sorted ranges.

### Checking Whether One Element Is Present

```cpp
bool
binary_search (ForwardIterator beg, ForwardIterator end, const T& value)
bool
binary_search (ForwardIterator beg, ForwardIterator end, const T& value,
BinaryPredicate op)
```

- Both forms return whether the sorted range [beg,end) contains an element equal to value.
- op is an optional binary predicate to be used as the sorting criterion: op(elem1,elem2)
- To obtain the position of an element for which you are searching: use lower_bound(), upper_bound(), or equal_range() (see pages 611 and 613).
- The caller has to ensure that the ranges are sorted according to the sorting criterion on entry.
- Complexity: logarithmic for random-access iterators, linear otherwise (at most, log(numElems) + 2 comparisons; but for other than random-access iterators, the number of operations to step through the elements is linear, making the total complexity linear).

The following program demonstrates how to use binary_search():

```cpp
// algo/binarysearch1.cpp
#include "algoStuff.hpp"
using namespace std;

int main()
{
  list<int> coll;

  INSERT_ELEMENTS(coll,1,9);
  PRINT_ELEMENTS(coll);

  // check existence of element with value 5
  if (binary_search(coll.cbegin(), coll.cend(), 5)) {
    cout << "5 is present" << endl;
  }
  else {
    cout << " 5 is not present" << endl;
  }

  // check existence of element with value 42
  if (binary_search(coll.cbegin(), coll.cend(), 42)) {
    cout << "42 is present" << endl;
  }
  else {
    cout << " 42 is not present" << endl;
  }
}
```

The program has the following output:

```
1 2 3 4 5 6 7 8 9
5 is present
42 is not present
```

### Checking Whether Several Elements Are Present

```cpp
bool
includes (InputIterator1 beg, InputIterator1 end,
          InputIterator2 searchBeg, InputIterator2 searchEnd)
```

```cpp
bool
includes (InputIterator1 beg, InputIterator1 end,
          InputIterator2 searchBeg, InputIterator2 searchEnd,
          BinaryPredicate op)
```

- Both forms return whether the sorted range [beg,end) contains all elements in the sorted range [searchBeg,searchEnd). That is, for each element in [searchBeg,searchEnd), there must be an equal element in [beg,end). If elements in [searchBeg,searchEnd) are equal, [beg,end) must contain the same number of elements. Thus, [searchBeg,searchEnd) must be a subset of [beg,end).
- op is an optional binary predicate to be used as the sorting criterion:
  op(elem1, elem2)
- The caller has to ensure that both ranges are sorted according to the same sorting criterion on entry.
- Complexity: linear (at most, 2*(numElems+numSearchElems) - 1 comparisons).

The following program demonstrates the usage of includes():

```cpp
// algo/includes1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;
    vector<int> search;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    search.push_back(3);
    search.push_back(4);
    search.push_back(7);
    PRINT_ELEMENTS(search,"search: ");

    // check whether all elements in search are also in coll
    if (includes (coll.cbegin(), coll.cend(),
                  search.cbegin(), search.cend())) {
        cout << "all elements of search are also in coll"
             << endl;
    }
    else {
        cout << "not all elements of search are also in coll"
             << endl;
    }
}
```

The program has the following output:

coll: 1 2 3 4 5 6 7 8 9
search: 3 4 7
all elements of search are also in coll
