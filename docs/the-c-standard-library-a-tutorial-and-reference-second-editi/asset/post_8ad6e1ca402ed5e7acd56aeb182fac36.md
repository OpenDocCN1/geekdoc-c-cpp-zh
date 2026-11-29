
```cpp
// count elements with even value
num = count_if (coll.begin(), coll.end(), // range
                [] (int elem){            // criterion
                    return elem%2==0;
                });
cout << "number of elements with even value: " << num << endl;

// count elements that are greater than value 4
num = count_if (coll.begin(), coll.end(), // range
                [] (int elem){            // criterion
                    return elem>4;
                });
cout << "number of elements greater than 4: " << num << endl;
}
```

The program has the following output:

```
coll:  1 2 3 4 5 6 7 8 9
number of elements equal to 4:        1
number of elements with even value: 4
number of elements greater than 4: 5
```

Instead of using a lambda, which checks whether the element is even, you could use binders like the following expression:

```
std::bind(std::logical_not<bool>(),
          std::bind(std::modulus<int>(), std::placeholders::_1, 2));
```

or even the deprecated expression:

```
std::not1(std::bind2nd(std::modulus<int>(), 2))
```

See Section 10.2.4, page 497, for more details regarding these expressions.

## 11.5.2 Minimum and Maximum

```
ForwardIterator
min_element (ForwardIterator beg, ForwardIterator end)
ForwardIterator
min_element (ForwardIterator beg, ForwardIterator end, CompFunc op)
ForwardIterator
max_element (ForwardIterator beg, ForwardIterator end)
ForwardIterator
max_element (ForwardIterator beg, ForwardIterator end, CompFunc op)
```

```
pair<ForwardIterator,ForwardIterator>
minmax_element (ForwardIterator beg, ForwardIterator end)
ForwardIterator
minmax_element (ForwardIterator beg, ForwardIterator end, CompFunc op)
```

- These algorithms return the position of the minimum, the maximum element, or a pair of the minimum and the maximum element in the range `[beg,end)`.
- The versions without `op` compare the elements with operator `<`.
- `op` is used to compare two elements:
  `op(elem1, elem2)`
- It should return true when the first element is less than the second element.
- If more than one minimum or maximum element exists, `min_element()` and `max_element()` return the first found; `minmax_element()` returns the first minimum but the last maximum element, so `max_element()` and `minmax_element()` don't yield the same maximum element.
- If the range is empty, the algorithms return `beg` or a `pair(beg,beg)`.
- `op` should not modify the passed arguments.
- Complexity: linear (`numElems-1` comparisons or calls of `op()`, respectively, for `min_element()` and `max_element()`) and `3/2*(numElems-1)` comparisons or calls of `op()`, respectively, for `minmax_element()`.

The following program prints the minimum and the maximum of the elements in `coll`, using `min_element()` and `max_element()`, as well as `minmax_element()`, and, by using `absless()`, prints the minimum and the maximum of the absolute values:

```
// algo/minmax1.cpp
#include <cstdlib>
#include "algostuff.hpp"
using namespace std;
bool absless (int elem1, int elem2)
{
    return abs(elem1) < abs(elem2);
}
int main()
{
    deque<int> coll;
    INSERT_ELEMENTS(coll,2,6);
    INSERT_ELEMENTS(coll,-3,6);
    PRINT_ELEMENTS(coll);
```

// process and print minimum and maximum
cout << "minimum: "
     << *min_element(coll.begin(), coll.end())
     << endl;
cout << "maximum: "
     << *max_element(coll.begin(), coll.end())
     << endl;

// print min and max and their distance using minmax_element()
auto mm = minmax_element(coll.begin(), coll.end());
cout << "min: " << * (mm.first) << endl;   // print minimum
cout << "max: " << * (mm.second) << endl;  // print maximum
cout << "distance: " << distance(mm.first, mm.second) << endl;

// process and print minimum and maximum of absolute values
cout << "minimum of absolute values: "
     << *min_element(coll.begin(), coll.end(),
                     absless)
     << endl;
cout << "maximum of absolute values: "
     << *max_element(coll.begin(), coll.end(),
                     absless)
     << endl;
}
```

The program has the following output:

```
2 3 4 5 6 -3 -2 -1 0 1 2 3 4 5 6
minimum: -3
maximum: 6
min: -3
max: 6
distance: 9
minimum of absolute values: 0
maximum of absolute values: 6
```

Note that the algorithms return the position of the maximum or minimum element, respectively. Thus, you must use the unary operator * to print their values:

```
auto mm = minmax_element(coll.begin(), coll.end());
cout << "min: " << * (mm.first) << endl;
cout << "max: " << * (mm.second) << endl;
```

Note also that minmax_element() yields the last maximum, so the distance (see Section 9.3.3, page 445) is 9. By using max_element(), the distance would be -1.

## 11.5.3 Searching Elements

### Search First Matching Element

```
InputIterator
find (InputIterator beg, InputIterator end, const Tk value)
```

```
InputIterator
find_if (InputIterator beg, InputIterator end, UnaryPredicate op)
```

```
InputIterator
find_if_not (InputIterator beg, InputIterator end, UnaryPredicate op)
```

- The first form returns the position of the first element in the range [beg,end) that has a value equal to value.
- The second form returns the position of the first element in the range [beg,end) for which the unary predicate op(elem) yields true.
- The third form (available since C++11) returns the position of the first element in the range [beg,end) for which the unary predicate op(elem) yields false.
- All algorithms return end if no matching elements are found.
- Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.
- op should not modify the passed arguments.
- If the range is sorted, you should use the lower_bound(), upper_bound(), equal_range(), or binary_search() algorithms (see Section 11.10, page 608).
- Associative and unordered containers provide an equivalent member function, find() (see Section 8.3.3, page 405), which has a better complexity (logarithmic for associative and even constant for unordered containers).
- Complexity: linear (at most, numElems comparisons or calls of op(), respectively).

The following example demonstrates how to use find() to find a subrange starting with the first element with value 4 and ending after the second 4, if any:

```
// algo/find1.cpp
#include "algostuff.hpp"
using namespace std;
int main()
{
   list<int> coll;
```

INSERT_ELEMENTS(coll,1,9);
INSERT_ELEMENTS(coll,1,9);

PRINT_ELEMENTS(coll,"coll: ");

// find first element with value 4
list<int>::iterator pos1;
pos1 = find (coll.begin(), coll.end(), // range
             4); // value

// find second 4 with value 4
// - note: continue the search behind the first 4 (if any)
list<int>::iterator pos2;
if (pos1 != coll.end()) {
    pos2 = find (++pos1, coll.end(), // range
                 4); // value
}

// print all elements from first to second 4 (both included)
// - note: now we need the position of the first 4 again (if
if (pos1!=coll.end() && pos2!=coll.end()) {
    copy (--pos1, ++pos2,
          ostream_iterator<int>(cout, " "));
    cout << endl;
}
}
```

To find the second 4, you must increment the position of the first 4. However, incrementing end() of a collection results in undefined behavior. Thus, if you are not sure, you should check the return value of find() before you increment it. The program has the following output:

```
coll: 1 2 3 4 5 6 7 8 9 1 2 3 4 5 6 7 8 9
4 5 6 7 8 9 1 2 3 4
```

You can call find() twice for the same range but with two different values. However, you have to be careful to use the same beginning and the end of a subrange of elements; otherwise, the subrange might not be valid. See Section 6.4.1, page 203, for a discussion of possible problems and for an example.

The following example demonstrates how to use find_if() and find_if_not() to find elements according to very different search criteria:

```
// algo/find2.cpp

#include "algostuff.hpp"
using namespace std;
using namespace std::placeholders;
```
