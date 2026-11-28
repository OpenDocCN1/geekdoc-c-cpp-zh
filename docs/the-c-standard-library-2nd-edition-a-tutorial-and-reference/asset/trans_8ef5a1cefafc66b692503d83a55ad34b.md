

AddValue<> 类定义了函数对象，用于向传递给构造函数的每个元素添加一个值。有关此示例的更多详细信息，请参见第 6.10.1 节，第 237 页。

另请注意，您也可以通过以下方式使用 transform() 算法来实现相同的操作（参见第 11.6.3 节，第 563 页）：

```
// add 10 to each element
transform (coll.begin(), coll.end(),      // source range
           coll.begin(),                  // destination range
           [](int elem){                  // operation
               return elem + 10;
           });

...

// add value of first element to each element
transform (coll.begin(), coll.end(),      // source range
           coll.begin(),                  // destination range
           [=](int elem){                 // operation
               return elem + *coll.begin();
           });
```

有关 for_each() 和 transform() 的一般比较，请参见第 11.2.2 节，第 509 页。

第三个示例演示了如何使用 for_each() 算法的返回值。由于 for_each() 具有返回其操作的特殊属性，您可以在算法内部处理并返回结果：

```
// algo/foreach3.cpp
#include "algostuff.hpp"
using namespace std;

// function object to process the mean value
class MeanValue {
private:
    long num;          // number of elements
    long sum;          // sum of all element values
public:
    // constructor
    MeanValue () : num(0), sum(0) {
    }

    // function call
    // - process one more element of the sequence
    void operator() (int elem) {
        num++;         // increment count
        sum += elem;   // add value
    }

// return mean value (implicit type conversion)
operator double() {
    return static_cast<double>(sum) / static_cast<double>(num);
};

int main()
{
    vector<int> coll;

    INSERT_ELEMENTS(coll,1,8);

    // process and print mean value
    double mv = for_each (coll.begin(), coll.end(), // range
                          MeanValue()); // operation
    cout << "mean value: " << mv << endl;
}
```

程序的输出如下：

mean value: 4.5

您也可以使用 lambda 并通过引用传递要返回的值。但是，在此场景中，lambda 不一定更好，因为函数对象真正封装了 sum 作为内部状态以及将 sum 除以元素个数的最终除法。有关详细信息，请参见第 10.1.3 节，第 482 页。

## 11.5 非修改算法

本节介绍的算法使您能够在不修改元素值或更改其顺序的情况下访问元素。

### 11.5.1 计数元素

```
difference_type
```

```
count (InputIterator beg, InputIterator end, const T& value)
```

```
difference_type
```

```
count_if (InputIterator beg, InputIterator end, UnaryPredicate op)
```

- 第一种形式计算范围 [beg,end) 中等于 value 的元素数量。
- 第二种形式计算范围 [beg,end) 中一元谓词 op(elem) 为 true 的元素数量。
- 返回值的类型 difference_type 是迭代器的差值类型：
  typename iterator_traits<InputIterator>::difference_type
  （第 9.5 节，第 466 页，介绍了迭代器特性。）
- 请注意，op 在函数调用期间不应更改其状态。有关详细信息，请参见第 10.1.4 节，第 483 页。
- op 不应修改传递的参数。
- 关联容器和无序容器提供类似的成员函数 count()，用于计算具有某个值作为键的元素数量（参见第 8.3.3 节，第 404 页）。
- 复杂度：线性（分别为 numElems 次比较或 op() 调用）。

以下示例根据各种标准计算元素：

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
    num = count (coll.cbegin(), coll.cend(), // range
                 4); // value
    cout << "number of elements equal to 4: "
         << num << endl;

// count elements with even value
num = count_if (coll.cbegin(), coll.cend(), // range
                [] (int elem){             // criterion
                    return elem%2==0;
                });
cout << "number of elements with even value: " << num << endl;

// count elements that are greater than value 4
num = count_if (coll.cbegin(), coll.cend(), // range
                [] (int elem){             // criterion
                    return elem>4;
                });
cout << "number of elements greater than 4: " << num << endl;
}
```

程序的输出如下：

```
coll: 1 2 3 4 5 6 7 8 9
number of elements equal to 4: 1
number of elements with even value: 4
number of elements greater than 4: 5
```

与使用检查元素是否为偶数的 lambda 不同，您可以使用类似以下表达式的绑定器：

```
std::bind(std::logical_not<bool>(),
          std::bind(std::modulus<int>(), std::placeholders::_1,2)));
```

或者甚至是已弃用的表达式：

```
std::not1(std::bind2nd(std::modulus<int>(),2))
```

有关这些表达式的更多详细信息，请参见第 10.2.4 节，第 497 页。

### 11.5.2 最小值和最大值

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
minmax_element (ForwardIterator beg,ForwardIterator end)
```

```
pair<ForwardIterator,ForwardIterator>
minmax_element (ForwardIterator beg,ForwardIterator end,CompFunc op)
```

- 这些算法返回范围 `[beg,end)` 中最小元素、最大元素或最小和最大元素对的位置。
- 不带 `op` 的版本使用运算符 `<` 比较元素。
- `op` 用于比较两个元素：
  `op(elem1,elem2)`
  当第一个元素小于第二个元素时，它应返回 true。
- 如果存在多个最小或最大元素，`min_element()` 和 `max_element()` 返回找到的第一个；`minmax_element()` 返回第一个最小元素但最后一个最大元素，因此 `max_element()` 和 `minmax_element()` 不会产生相同的最大元素。
- 如果范围为空，算法返回 `beg` 或 pair<beg,beg>。
- `op` 不应修改传递的参数。
- 复杂度：线性（`min_element()` 和 `max_element()` 分别为 `numElems-1` 次比较或 `op()` 调用；`minmax_element()` 为 `3/2 (numElems-1)` 次比较或 `op()` 调用）。

以下程序使用 `min_element()` 和 `max_element()` 以及 `minmax_element()` 打印 coll 中元素的最小值和最大值，并通过使用 `absLess()` 打印绝对值的最小值和最大值：

```
// algo/minmax1.cpp
#include <cstdlib>
#include "algostuff.hpp"
using namespace std;

bool absLess (int elem1, int elem2)
{
    return abs(elem1) < abs(elem2);
}

int main()
{
    deque<int> coll;

    INSERT_ELEMENTS(coll,2,6);
    INSERT_ELEMENTS(coll,-3,6);

    PRINT_ELEMENTS(coll);

// process and print minimum and maximum
cout << "minimum: "
     << *min_element(coll.cbegin(), coll.cend())
     << endl;
cout << "maximum: "
     << *max_element(coll.cbegin(), coll.cend())
     << endl;

// print min and max and their distance using minmax_element()
auto mm = minmax_element(coll.cbegin(), coll.cend());
cout << "min: " << *(mm.first) << endl; // print minimum
cout << "max: " << *(mm.second) << endl; // print maximum
cout << "distance: " << distance(mm.first, mm.second) << endl;

// process and print minimum and maximum of absolute values
cout << "minimum of absolute values: "
     << *min_element(coll.cbegin(), coll.cend(),
                     absLess)
     << endl;
cout << "maximum of absolute values: "
     << *max_element(coll.cbegin(), coll.cend(),
                     absLess)
     << endl;
}
```

程序的输出如下：

2 3 4 5 6 -3 -2 -1 0 1 2 3 4 5 6
minimum: -3
maximum: 6
min: -3
max: 6
distance: 9
minimum of absolute values: 0
maximum of absolute values: 6

请注意，算法分别返回最大或最小元素的位置。因此，您必须使用一元运算符 * 来打印它们的值：

```
auto mm = minmax_element(coll.begin(), coll.end());
cout << "min: " << *(mm.first) << endl;
cout << "max: " << *(mm.second) << endl;
```

另请注意，minmax_element() 产生最后一个最大值，因此距离（参见第 9.3.3 节，第 445 页）为 9。使用 max_element() 时，距离将为 -1。

