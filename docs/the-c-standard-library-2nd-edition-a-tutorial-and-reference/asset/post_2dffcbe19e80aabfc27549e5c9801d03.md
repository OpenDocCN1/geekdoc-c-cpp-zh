
- The first and third forms use operator `<` to compare elements. The second and fourth forms use the binary predicate `op(elem1, elem2)` which should return true if `elem1` is "less than" `elem2`.
- If the range is empty or has only one element, the algorithms return true or end, respectively.
- Note that `op` should not change its state during a function call. See Section 10.1.4, page 483, for details.
- `op` should not modify the passed arguments.
- These algorithms are available since C++11.
- Complexity: linear (at most `numElems`-1 calls of `<` or `op()`).

The following program demonstrates the use of these algorithms:

```cpp
// algo/issorted1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll1 = { 1, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
    PRINT_ELEMENTS(coll1,"coll1: ");

// check whether coll1 is sorted
if (is_sorted(coll1.begin(), coll1.end())) {
    cout << "coll1 is sorted" << endl;
}
else {
    cout << "coll1 is not sorted" << endl;
}

map<int,string> coll2;
coll2 = { {1,"Bill"}, {2,"Jim"}, {3,"Nico"}, {4,"Liu"}, {5,"Ai"} };
PRINT_MAPPED_ELEMENTS(coll2,"coll2: ");

// define predicate to compare names
auto compareName = [] (const pair<int,string>& e1,
                       const pair<int,string>& e2){
    return e1.second<e2.second;
};

// check whether the names in coll2 are sorted
if (is_sorted(coll2.cbegin(), coll2.end(),
       compareName)) {
    cout << "names in coll2 are sorted" << endl;
}
else {
    cout << "names in coll2 are not sorted" << endl;
}

// print first unsorted name
auto pos = is_sorted_until(coll2.cbegin(), coll2.cend(),
                            compareName);

if (pos != coll2.end()) {
    cout << "first unsorted name: " << pos->second << endl;
}
}
```

The program has the following output:

```
coll1: 1 1 2 3 4 5 6 7 8 9
coll1 is sorted
coll2: [1,Bill] [2,Jim] [3,Nico] [4,Liu] [5,Ai]
names in coll2 are not sorted
first unsorted name: Liu
```

Note that `is_sorted_until()` returns the position of the first unsorted element as an iterator, so we have to call `pos->second` to access the name (the value of the key/value pair).

## Check for Being Partitioned

```
bool is_partitioned(InputIterator beg, InputIterator end, UnaryPredicate op)
```

### ForwardIterator

```
partition_point(ForwardIterator beg, ForwardIterator end, BinaryPredicate op)
```

- `is_partitioned()` returns whether the elements in the range `[beg,end)` are partitioned, so all the elements fulfilling the predicate `op()` are positioned before all elements that do not fulfill it.
- `partition_point()` returns the position of the first element in the partitioned range `[beg,end)`. Thus, for `[beg,end)`, `is_partitioned()` has to yield true on entry.
- The algorithms use the binary predicate `op(elem1, elem2)` which should return true if `elem1` is "less than" `elem2`.
- If the range is empty, `partition_point()` returns `end`.
- Note that `op` should not change its state during a function call. See Section 10.1.4, page 483, for details.
- `op` should not modify the passed arguments.
- These algorithms are available since C++11.
- Complexity:
  - `is_partitioned()`: linear (at most `numElems` calls of `op()`).
  - `partition_point()`: logarithmic for random-access iterators and linear otherwise (in any case, at most `log(numElems)` calls of `op()`).

The following program demonstrates the use of these algorithms:

```cpp
// algo/is_partitioned1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll = { 5, 3, 9, 1, 3, 4, 8, 2, 6 };
    PRINT_ELEMENTS(coll,"coll: ");

    // define predicate: check whether element is odd:
    auto isOdd = [] (int elem) {
                    return elem%2==1;
                 };

    // check whether coll is partitioned in odd and even elements
    if (is_partitioned(coll.cbegin(), coll.cend(), // range
                        isOdd)) {                 // predicate
        cout << "coll is partitioned" << endl;

        // find first even element:
        auto pos = partition_point(coll.cbegin(), coll.cend(),
                                    isOdd);
        cout << "first even element: " << *pos << endl;
    }
    else {
        cout << "coll is not partitioned" << endl;
    }
}
```

The program has the following output:

```
coll: 5 3 9 1 3 4 8 2 6
coll is partitioned
first even element: 4
```

## Check for Being a Heap (Maximum Element First)

```
bool is_heap(RandomAccessIterator beg, RandomAccessIterator end)
```

```
bool is_heap(RandomAccessIterator beg, RandomAccessIterator end, BinaryPredicate op)
```

```
RandomAccessIterator is_heap_until(RandomAccessIterator beg, RandomAccessIterator end)
```

```
RandomAccessIterator is_heap_until(RandomAccessIterator beg, RandomAccessIterator end,
BinaryPredicate op)
```

- `is_heap()` returns whether the elements in the range `[beg,end)` are a heap (see Section 11.9.4, page 604), which means that `beg` is (one of) the maximum element(s).
- `is_heap_until()` returns the position of the first element in the range `[beg,end)` that breaks the sorting as a heap (is larger than the first element) or `end` if none.
- The first and third forms use operator `<` to compare elements. The second and fourth forms use the binary predicate
  `op(elem1,elem2)`
  which should return true if `elem1` is "less than" `elem2`.
- If the range is empty or has only one element, the algorithms return `true` or `end`, respectively.
- Note that `op` should not change its state during a function call. See Section 10.1.4, page 483, for details.
- `op` should not modify the passed arguments.
- These algorithms are available since C++11.
- Complexity: linear (at most `numElems`-1 calls of `<` or `op()`).

The following demonstrates the use of these algorithms:

```cpp
// algo/isheap1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll1 = { 9, 8, 7, 7, 7, 5, 4, 2, 1 };
    vector<int> coll2 = { 5, 3, 2, 1, 4, 7, 9, 8, 6 };
    PRINT_ELEMENTS(coll1,"coll1: ");
    PRINT_ELEMENTS(coll2,"coll2: ");

    // check whether the collections are heaps
    cout << boolalpha << "coll1 is heap: "
        << is_heap(coll1.cbegin(), coll1.cend()) << endl;
    cout << "coll2 is heap: "
        << is_heap(coll2.cbegin(), coll2.cend()) << endl;

    // print the first element that is not a heap in coll2
    auto pos = is_heap_until(coll2.cbegin(), coll2.cend());
    if (pos != coll2.end()) {
        cout << "first non-heap element: " << *pos << endl;
    }
}
```

The program has the following output:

```
coll1: 9 8 7 7 7 5 4 2 1
coll2: 5 3 2 1 4 7 9 8 6
coll1 is heap: true
coll2 is heap: false
first non-heap element: 4
```

## All, Any, or None

```
bool all_of(InputIterator beg, InputIterator end, UnaryPredicate op)
bool any_of(InputIterator beg, InputIterator end, UnaryPredicate op)
bool none_of(InputIterator beg, InputIterator end, UnaryPredicate op)
```

- These algorithms return whether for all, any (at least one), or none of the elements in the range `[beg,end)`, the unary predicate `op(elem)` yields true.
- If the range is empty, `all_of()` and `none_of()` return true, whereas `any_of()` returns false.
- Note that `op` should not change its state during a function call. See Section 10.1.4, page 483, for details.
- `op` should not modify the passed arguments.
- These algorithms are available since C++11.
- Complexity: linear (at most `numElems` calls of `op()`).

The following demonstrates the use of these algorithms:

```cpp
// algo/allanynone1.cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
  vector<int> coll;
  vector<int>::iterator pos;
  INSERT_ELEMENTS(coll,1,9);
  PRINT_ELEMENTS(coll, "coll: ");
  // define an object for the predicate (using a lambda)
  auto isEven = [](int elem) {
    return elem%2==0;
  };
  // print whether all, any, or none of the elements are/is even
  cout << boolalpha << "all even?: " << endl
       << all_of(coll.cbegin(),coll.cend(), isEven) << endl;
  cout << "any even?: " << endl
       << any_of(coll.cbegin(),coll.cend(), isEven) << endl;
  cout << "none even?: " << endl
       << none_of(coll.cbegin(),coll.cend(), isEven) << endl;
}
```

The program has the following output:

```
coll: 1 2 3 4 5 6 7 8 9
all even?: false
any even?: true
none even?: false
```
