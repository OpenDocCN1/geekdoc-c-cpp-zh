# 11.5 Nonmodifying Algorithms

The algorithms presented in this section enable you to access elements without modifying their values or changing their order.

# 11.5.1 Counting Elements

```
difference_type count (InputIterator beg, InputIterator end, const T& value)
```

difference_type

```
count_if (InputIterator beg, InputIterator end, UnaryPredicate op)
```

+   - The first form counts the elements in the range [beg,end) that are equal to value value.
+   - The second form counts the elements in the range [beg,end) for which the unary predicate op(elem) yields true.

The type of the return value, difference_type, is the difference type of the iterator: typename iterator_traits<InputIterator>::difference_type (Section 9.5, page 466, introduces iterator traits.)

Note that op should not change its state during a function call. See Section 10.1.4, page 483, for details.

+   - op should not modify the passed arguments.
+   - Associative and unordered containers provide a similar member function, count(), to count the number of elements that have a certain value as key (see Section 8.3.3, page 404).
+   - Complexity: linear (numElem comparisons or calls of op(), respectively).

The following example counts elements according to various criteria:

```
// algo/count1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;
    int num;
    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll,"coll: ");

    // count elements with value 4
    num = count (coll.beging(), coll.end(), // range
                 4);                        // value
    cout << "number of elements equal to 4: " << num << endl;
```