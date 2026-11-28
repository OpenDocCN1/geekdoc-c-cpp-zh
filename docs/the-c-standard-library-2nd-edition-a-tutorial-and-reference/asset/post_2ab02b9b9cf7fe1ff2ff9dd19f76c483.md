
## Example of All Merging Algorithms

The following example compares the various algorithms that combine elements of two sorted source ranges, demonstrating how they work and differ:

```cpp
// algo/sorted1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> c1 = { 1, 2, 2, 4, 6, 7, 7, 9 };
    deque<int> c2 = { 2, 2, 2, 3, 6, 6, 8, 9 };

    // print source ranges
    cout << "c1: ";
    copy (c1.cbegin(), c1.cend(),
          ostream_iterator<int>(cout, " "));
    cout << endl;
    cout << "c2: ";
    copy (c2.cbegin(), c2.cend(),
          ostream_iterator<int>(cout, " "));
    cout << '\n' << endl;

    // sum the ranges by using merge()
    cout << "merge(): ";
    merge (c1.begin(), c1.end(),
           c2.cbegin(), c2.cend(),
           ostream_iterator<int>(cout, " "));
    cout << endl;

    // unite the ranges by using set_union()
    cout << "set_union(): ";
    set_union (c1.begin(), c1.end(),
               c2.cbegin(), c2.cend(),
               ostream_iterator<int>(cout, " "));
    cout << endl;

    // intersect the ranges by using set_intersection()
    cout << "set_intersection(): ";
    set_intersection (c1.cbegin(), c1.cend(),
                      c2.cbegin(), c2.cend(),
                      ostream_iterator<int>(cout, " "));
    cout << endl;

    // determine elements of first range without elements of second range
    // by using set_difference()
    cout << "set_difference(): ";
    set_difference (c1.cbegin(), c1.cend(),
                    c2.cbegin(), c2.cend(),
                    ostream_iterator<int>(cout, " "));
    cout << endl;

    // determine difference the ranges with set_symmetric_difference()
    cout << "set_symmetric_difference(): ";
    set_symmetric_difference (c1.cbegin(), c1.cend(),
                              c2.cbegin(), c2.cend(),
                              ostream_iterator<int>(cout, " "));
    cout << endl;
}
```

The program has the following output:

```text
c1: 1 2 2 4 6 7 7 9
c2: 2 2 2 3 6 6 8 9
merge(): 1 2 2 2 2 3 4 6 6 6 7 7 8 9 9
set_union(): 1 2 2 2 3 4 6 6 7 7 8 9 9
set_intersection(): 2 2 6 9
set_difference(): 1 4 7 7
set_symmetric_difference(): 1 2 3 4 6 7 7 8
```

## Merging Consecutive Sorted Ranges

```cpp
void inplace_merge (BidirectionalIterator beg1, BidirectionalIterator end1,
                    BidirectionalIterator beg2, BidirectionalIterator end2)
```

```cpp
void inplace_merge (BidirectionalIterator beg1, BidirectionalIterator end1,
                    BidirectionalIterator beg2, BidirectionalIterator end2,
                    BinaryPredicate op)
```

- Both forms merge the consecutive sorted source ranges [beg1,end1) and [beg2,end2) so that the range [beg1,end2) contains the elements as a sorted summary range.
- Complexity: linear (numElems-1 comparisons) if enough memory available, or n-log-n otherwise (numElems*log(numElems) comparisons).

The following program demonstrates the use of inplace_merge():

```cpp
// algo/inplacemerge1.cpp

#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;

    // insert two sorted sequences
    INSERT_ELEMENTS(coll,1,7);
    INSERT_ELEMENTS(coll,1,8);
    PRINT_ELEMENTS(coll);

    // find beginning of second part (element after 7)
    list<int>::iterator pos;
    pos = find (coll.begin(), coll.end(),
                7); // value
    ++pos;

    // merge into one sorted range
    inplace_merge (coll.begin(), pos, coll.end());
    PRINT_ELEMENTS(coll);
}
```

The program has the following output:

```text
1 2 3 4 5 6 7 1 2 3 4 5 6 7 8
1 1 2 2 3 3 4 4 5 5 6 6 7 7 8
```

## 11.11 Numeric Algorithms

This section presents the STL algorithms that are provided for numeric processing. However, you can process other than numeric values. For example, you can use accumulate() to process the sum of several strings. To use the numeric algorithms, you have to include the header file <numeric>:

```cpp
#include <numeric>
```

### 11.11.1 Processing Results

### Computing the Result of One Sequence

```cpp
T accumulate (InputIterator beg, InputIterator end,
              T initValue)
```

```cpp
T accumulate (InputIterator beg, InputIterator end,
              T initValue, BinaryFun op)
```

- The first form computes and returns the sum of initValue and all elements in the range [beg,end). In particular, it calls the following for each element:
  initValue = initValue + elem

- The second form computes and returns the result of calling op for initValue and all elements in the range [beg,end). In particular, it calls the following for each element:
  initValue = op(initValue,elem)

- Thus, for the values
  a1 a2 a3 a4 ...
  they compute and return either
  initValue + a1 + a2 + a3 + ...
  or
  initValue op a1 op a2 op a3 op ...
  respectively.

- If the range is empty (beg==end), both forms return initValue.

- op must not modify the passed arguments.

- Complexity: linear (numElems calls of operator + or op(), respectively).

The following program demonstrates how to use accumulate() to process the sum and the product of all elements of a range:

```cpp
// algo/accumulate1.cpp
#include "algostuff.hpp"
using namespace std;
```

```cpp
int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll);

    // process sum of elements
    cout << "sum: "
         << accumulate (coll.cbegin(), coll.cend(), // range
                        0) // initial value
         << endl;

    // process sum of elements less 100
    cout << "sum: "
         << accumulate (coll.cbegin(), coll.cend(), // range
                        -100) // initial value
         << endl;

    // process product of elements
    cout << "product: "
         << accumulate (coll.cbegin(), coll.cend(), // range
                        1, // initial value
                        multiplies<int>()) // operation
         << endl;

    // process product of elements (use 0 as initial value)
    cout << "product: "
         << accumulate (coll.cbegin(), coll.cend(), // range
                        0, // initial value
                        multiplies<int>()) // operation
         << endl;
}
```

The program has the following output:

```text
1 2 3 4 5 6 7 8 9
sum: 45
sum: -55
product: 362880
product: 0
```

The last output is 0 because any value multiplied by zero is zero.

### Computing the Inner Product of Two Sequences

```cpp
T
inner_product (InputIterator1 beg1, InputIterator1 end1,
               InputIterator2 beg2, T initValue)
```

```cpp
T
inner_product (InputIterator1 beg1, InputIterator1 end1,
               InputIterator2 beg2, T initValue,
               BinaryFun op1, BinaryFun op2)
```

- The first form computes and returns the inner product of initValue and all elements in the range [beg,end) combined with the elements in the range starting with beg2. In particular, it calls the following for all corresponding elements:
  initValue = initValue + elem1 * elem2

- The second form computes and returns the result of calling op for initValue and all elements in the range [beg,end) combined with the elements in the range starting with beg2. In particular, it calls the following for all corresponding elements:
  initValue = op1(initValue, op2(elem1, elem2))

- Thus, for the values
  a1 a2 a3 ...
  b1 b2 b3 ...
  they compute and return either
  initValue + (a1 * b1) + (a2 * b2) + (a3 * b3) + ...
  or
  initValue op1 (a1 op2 b1) op1 (a2 op2 b2) op1 (a3 op2 b3) op1 ...
  respectively.

- If the first range is empty (beg1==end1), both forms return initValue.

- The caller has to ensure that the range starting with beg2 contains enough elements.

- op1 and op2 must not modify their arguments.

- Complexity: linear (numElems calls of operators + and * or numElems calls of op1() and op2(), respectively).

The following program demonstrates how to use inner_product (). It processes the sum of products and the product of the sums for two sequences:

```cpp
// algo/innerproduct1.cpp
#include "algostuff.hpp"
using namespace std;
```

```cpp
int main()
{
    list<int> coll;

    INSERT_ELEMENTS(coll,1,6);
    PRINT_ELEMENTS(coll);

    // process sum of all products
    //(0 + 1*1 + 2*2 + 3*3 + 4*4 + 5*5 + 6*6)
    cout << "inner product: "
         << inner_product (coll.begin(), coll.end(), // first range
                           coll.begin(),             // second range
                           0)                        // initial value
         << endl;

    // process sum of 1*6... 6*1
    //(0 + 1*6 + 2*5 + 3*4 + 4*3 + 5*2 + 6*1)
    cout << "inner reverse product: "
         << inner_product (coll.begin(), coll.end(), // first range
                           coll.crbegin(),           // second range
                           0)                        // initial value
         << endl;

    // process product of all sums
    //(1 + 1*1 + 2*2 + 3*3 + 4*4 + 5*5 + 6*6)
    cout << "product of sums: "
         << inner_product (coll.begin(), coll.end(), // first range
                           coll.begin(),             // second range
                           1,                        // initial value
                           multiplies<int>(),        // outer operation
                           plus<int>())              // inner operation
         << endl;
}
```

The program has the following output:

```text
1 2 3 4 5 6
inner product: 91
inner reverse product: 56
product of sums: 46080
```
