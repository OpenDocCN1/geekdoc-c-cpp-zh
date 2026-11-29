

## 所有合并算法示例

以下示例比较了合并两个有序源范围元素的各种算法，演示它们的工作原理及差异：

```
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
    cout << "\n" << endl;

    // sum the ranges by using merge()
    cout << "merge():" << endl;
    merge (c1.cbegin(), c1.cend(),
           c2.cbegin(), c2.cend(),
           ostream_iterator<int>(cout, " "));
    cout << endl;

    // unite the ranges by using set_union()
    cout << "set_union():" << endl;
    set_union (c1.cbegin(), c1.cend(),
               c2.cbegin(), c2.cend(),
               ostream_iterator<int>(cout, " "));
    cout << endl;

    // intersect the ranges by using set_intersection()
    cout << "set_intersection():" << endl;
    set_intersection (c1.begin(), c1.end(),
                      c2.begin(), c2.end(),
                      ostream_iterator<int>(cout, " "));
    cout << endl;

    // determine elements of first range without elements of second range
    // by using set_difference()
    cout << "set_difference(): ";
    set_difference (c1.begin(), c1.end(),
                    c2.begin(), c2.end(),
                    ostream_iterator<int>(cout, " "));
    cout << endl;

    // determine the difference of the ranges with set_symmetric_difference()
    cout << "set_symmetric_difference(): ";
    set_symmetric_difference (c1.begin(), c1.end(),
                              c2.begin(), c2.end(),
                              ostream_iterator<int>(cout, " "));
    cout << endl;
}
```

程序输出如下：

```
c1:       1 2 2 4 6 7 7 9
c2:       2 2 2 3 6 6 8 9
merge():   1 2 2 2 2 3 4 6 6 6 7 7 8 9 9
set_union(): 1 2 2 2 3 4 6 6 7 7 8 9 9
set_intersection(): 2 2 6 9
set_difference(): 1 4 7 7
set_symmetric_difference(): 1 2 3 4 6 7 7 8
```

## 合并连续有序范围

```
void
inplace_merge (BidirectionalIterator beg1, BidirectionalIterator end1, BidirectionalIterator beg2,
BidirectionalIterator end2)
void inplace_merge (BidirectionalIterator beg1, BidirectionalIterator end1, BidirectionalIterator beg2,
BidirectionalIterator end2, BinaryPredicate op)
```

- 两种形式都合并连续的有序源范围 [beg1,end1) 和 [beg2,end2)，使得范围 [beg1,end2) 包含作为有序摘要范围的元素。
- 复杂度：如果有足够内存，则为线性（numElems-1 次比较），否则为 n*log*n（numElems*log(numElems) 次比较）。

以下程序演示了 inplace_merge() 的用法：

```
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
pos = find (coll.begin(), coll.end(), // range
7); // value
++pos;

// merge into one sorted range
inplace_merge (coll.begin(), pos, coll.end());

PRINT_ELEMENTS(coll);
}
```

程序输出如下：

```
1 2 3 4 5 6 7 1 2 3 4 5 6 7 8
1 1 2 2 3 3 4 4 5 5 6 6 7 7 8
```

## 11.11 数值算法

本节介绍用于数值处理的 STL 算法。不过，你也可以处理非数值。例如，可以使用 accumulate() 处理多个字符串的求和。要使用数值算法，必须包含头文件 <numeric>：

```
#include <numeric>
```

### 11.11.1 处理结果

### 计算单个序列的结果

```
T accumulate (InputIterator beg, InputIterator end,
T initValue)
```

```
T accumulate (InputIterator beg, InputIterator end,
T initValue, BinaryFunction op)
```

- 第一种形式计算并返回 initValue 与范围 [beg,end) 中所有元素的和。具体来说，它对每个元素调用以下操作：initValue = initValue + elem
- 第二种形式计算并返回对 initValue 和范围 [beg,end) 中所有元素调用 op 的结果。具体来说，它对每个元素调用以下操作：initValue = op(initValue,elem)
- 因此，对于值 a1 a2 a3 a4 ...，它们分别计算并返回 initValue + a1 + a2 + a3 + ... 或 initValue op a1 op a2 op a3 op ...
- 如果范围为空（beg==end），两种形式都返回 initValue。
- op 不得修改传递的参数。
- 复杂度：线性（分别调用 numElems 次 operator + 或 op()）。

以下程序演示了如何使用 accumulate() 处理范围中所有元素的和与乘积：

```
// algo/accumulate1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,9);
    PRINT_ELEMENTS(coll);

    // process sum of elements
    cout << "sum: "
         << accumulate (coll.begin(), coll.end(), // range
                        0)                       // initial value
         << endl;

    // process sum of elements less 100
    cout << "sum: "
         << accumulate (coll.begin(), coll.end(), // range
                        -100)                    // initial value
         << endl;

    // process product of elements
    cout << "product: "
         << accumulate (coll.begin(), coll.end(), // range
                        1,                        // initial value
                        multiplies<int>())        // operation
         << endl;

    // process product of elements (use 0 as initial value)
    cout << "product: "
         << accumulate (coll.begin(), coll.end(), // range
                        0,                        // initial value
                        multiplies<int>())        // operation
         << endl;
}
```

程序输出如下：
1 2 3 4 5 6 7 8 9
sum: 45
sum: -55
product: 362880
product: 0

最后一行输出为 0，因为任何值乘以零都为零。

### 计算两个序列的内积

```
T
inner_product (InputIterator1 beg1, InputIterator1 end1,
InputIterator2 beg2, T initValue)
```

```
T
inner_product (InputIterator1 beg1, InputIterator1 end1,
InputIterator2 beg2, T initValue,
BinaryFunc op1, BinaryFunc op2)
```

- 第一种形式计算并返回 initValue 与范围 [beg,end) 中所有元素与从 beg2 开始的范围中元素组合的内积。具体来说，它对所有对应元素调用以下操作：initValue = initValue + elem1 * elem2
- 第二种形式计算并返回对 initValue 与范围 [beg,end) 中所有元素以及从 beg2 开始的范围中元素组合调用 op 的结果。具体来说，它对所有对应元素调用以下操作：initValue = op1(initValue, op2(elem1, elem2))
- 因此，对于值 a1 a2 a3 ... 和 b1 b2 b3 ...，它们分别计算并返回 initValue + (a1 * b1) + (a2 * b2) + (a3 * b3) + ... 或 initValue op1 (a1 op2 b1) op1 (a2 op2 b2) op1 (a3 op2 b3) op1 ...
- 如果第一个范围为空（beg1==end1），两种形式都返回 initValue。
- 调用者必须确保从 beg2 开始的范围包含足够的元素。
- op1 和 op2 不得修改其参数。
- 复杂度：线性（分别调用 numElems 次运算符 + 和 * 或 numElems 次 op1() 和 op2()）。

以下程序演示了如何使用 inner_product()。它处理两个序列的乘积之和与和的乘积：

```
// algo/innerproduct1.cpp
#include "algostuff.hpp"
using namespace std;

int main()
{
    list<int> coll;

    INSERT_ELEMENTS(coll,1,6);
    PRINT_ELEMENTS(coll);

    // process sum of all products
    // (0 + 1*1 + 2*2 + 3*3 + 4*4 + 5*5 + 6*6)
    cout << " inner product: "
         << inner_product (coll.cbegin(), coll.cend(),    // first range
                           coll.cbegin(),                 // second range
                           0)                             // initial value
         << endl;

    // process sum of 1*6...6*1
    // (0 + 1*6 + 2*5 + 3*4 + 4*3 + 5*2 + 6*1)
    cout << " inner reverse product: "
         << inner_product (coll.cbegin(), coll.cend(),    // first range
                           coll.crbegin(),                // second range
                           0)                             // initial value
         << endl;

    // process product of all sums
    // (1 * 1+1 * 2+2 * 3+3 * 4+4 * 5+5 * 6+6)
    cout << " product of sums: "
         << inner_product (coll.cbegin(), coll.cend(),    // first range
                           coll.cbegin(),                 // second range
                           1,                             // initial value
                           multiplies<int>(),             // outer operation
                           plus<int>())                   // inner operation
         << endl;
}
```

程序输出如下：
1 2 3 4 5 6
inner product: 91
inner reverse product: 56
product of sums: 46080

