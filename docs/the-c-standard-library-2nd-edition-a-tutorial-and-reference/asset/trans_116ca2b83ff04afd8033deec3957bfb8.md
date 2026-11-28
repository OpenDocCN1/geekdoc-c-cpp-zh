

```
std::sort (coll.begin(), coll.end(),
 std::not2(std::less<int>()));
```

这看起来比下面更方便：

```
std::sort (coll.begin(), coll.end(),
 std::bind(std::logical_not<bool>(),
 std::bind(std::less<int>(),_1,_2)));
```

然而，not1() 和 not2() 没有实际应用场景，因为你可以直接在这里使用另一个预定义函数对象：

```
std::sort (coll.begin(), coll.end(),
 std::greater_equal<int>());
```

更重要的是，请注意，用 less<> 调用 not2() 无论如何都是错误的。你可能本意是将排序从升序改为降序。但 > 的否定仍是 >，而不是 <。事实上，greater_equal<> 甚至会导致未定义行为，因为 sort() 要求严格弱序（strict weak ordering），< 提供了这种序，而 >= 没有，因为它违反了反对称性（antisymmetric）的要求（参见第 7.7 节，第 314 页）。因此，你要么传递 greater<int>()

或者通过传递来交换参数顺序

```
bind(less<int>(),_2,_1)
```

有关使用 not1() 和 not2() 与弃用函数适配器的其他示例，请参见第 10.2.4 节，第 497 页。

### 10.2.3 函数适配器的用户定义函数对象

你也可以为用户定义的函数对象使用绑定器。以下示例展示了一个函数对象的完整定义，该对象处理第一个参数的第二个参数次幂：

```
// fo/fopow.hpp
#include <cmath>
template <typename T1, typename T2>
struct fopow
{
 T1 operator() (T1 base, T2 exp) const {
 return std::pow(base,exp);
 }
};
```

请注意，第一个参数和返回值具有相同的类型 T1，而指数可能具有不同的类型 T2。

以下程序展示了如何使用用户定义的函数对象 `fopow<>`。特别是，它将 `fopow<>()` 与 `bind()` 函数适配器一起使用：

```
// fo/fopow1.cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>
#include <functional>
#include "fopow.hpp"
using namespace std;
using namespace std::placeholders;

int main()
{
    vector<int> coll = { 1, 2, 3, 4, 5, 6, 7, 8, 9 };

    // print 3 raised to the power of all elements
    transform (coll.begin(), coll.end(),
               ostream_iterator<float>(cout, " "),
               bind(fopow<float,int>(),3,_1));          // operation
    cout << endl;

    // print all elements raised to the power of 3
    transform (coll.begin(), coll.end(),
               ostream_iterator<float>(cout, " "),
               bind(fopow<float,int>(),_1,3));          // operation
    cout << endl;
}
```

该程序的输出如下：

```
3 9 27 81 243 729 2187 6561 19683
1 8 27 64 125 216 343 512 729
```

请注意，`fopow<>()` 针对 `float` 和 `int` 类型实现。如果对底数和指数都使用 `int`，你将用两个 `int` 类型的参数调用 `pow()`，但这不可移植，因为根据标准，`pow()` 对多个但并非所有基本类型都有重载：

```
transform (coll.begin(), coll.end(),
           ostream_iterator<float>(cout, " "),
           bind(fopow<int,int>(),3,_1)); // ERROR: ambiguous
```

有关此问题的详细信息，请参见第 17.3 节，第 942 页。

### 10.2.4 弃用的函数适配器

表 10.3 列出了 C++ 标准库在 C++11 之前提供且现已弃用的预定义函数适配器类。6 以防你遇到这些弃用内容，以下是一些如何使用它们的简要示例。

| 表达式 | 效果 |
| :--- | :--- |
| `bind1st(op, arg)` | 调用 `op(arg, param)` |
| `bind2nd(op, arg)` | 调用 `op(param, arg)` |
| `ptr_fun(op)` | 调用 `op(param)` 或 `*op(param1, param2)` |
| `mem_fun(op)` | 为对象指针调用成员函数 `op()` |
| `mem_fun_ref(op)` | 为对象调用成员函数 `op()` |
| `not1(op)` | 一元否定：`!op(param)` |
| `not2(op)` | 二元否定：`!op(param1, param2)` |

表 10.3. 弃用的预定义函数适配器

请注意，这些适配器要求所用函数对象中具有某些类型定义。为定义这些类型，C++ 标准库为函数适配器提供了特殊基类：std::unary_function<> 和 std::binary_function<>。这些类现在也已弃用。

bind1st() 和 bind2nd() 的操作方式类似于 bind()，具有参数绑定到的固定位置。例如：

```
// find first element >42
std::find_if (coll.begin(), coll.end(),        // range
              std::bind2nd(std::greater<int>(), 42)) // criterion
```

但是，bind1st() 和 bind2nd() 不能用于将绑定器组合成绑定器，也不能直接传递普通函数。

not1() 和 not2() 几乎已弃用，因为它们仅与其他弃用函数适配器一起有用。例如：

```
std::find_if (coll.begin(), coll.end(),
              std::not1(std::bind2nd(std::modulus<int>(),2)));
```

查找第一个偶数 int 的位置（偶数除以 2 得 0，not1() 将其否定为 true）。但是，这看起来比使用新绑定器更方便：

```
std::find_if (coll.begin(), coll.end(),
              std::bind(std::logical_not<bool>(),
                        std::bind(std::modulus<int>(),
                                  std::placeholders::_1,
                                  2)));
```

6 虽然 not1() 和 not2() 并未正式弃用，但在实际使用中你需要其他弃用函数适配器。

在这里能够使用 lambda 确实是一种改进：

```
std::find_if (coll.begin(), coll.end(),
[] (int elem){
return elem%2==0;
});
```

ptr_fun() 的提供是为了能够调用普通函数。例如，假设你有一个全局函数，用于检查每个参数的某些内容：

```
bool check (int elem);
```

要查找检查不成功的第一个元素，你可以调用以下语句：

```
std::find_if (coll.begin(), coll.end(), // range
std::not1 (std::ptr_fun (check))); // search criterion
```

当你有一个两个参数的全局函数，并且例如想将其用作一元函数时，会使用 ptr_fun() 的第二种形式：

```
// find first string that is not empty
std::find_if (coll.begin(), coll.end(),
std::bind2nd (std::ptr_fun (strcmp), ""));
```

这里，使用 strcmp() C 函数将每个元素与空 C 字符串进行比较。如果两个字符串匹配，strcmp() 返回 0，相当于 false。因此，此次 find_if() 调用返回不是空字符串的第一个元素的位置。

mem_fun() 和 mem_fun_ref() 的提供是为了定义调用成员函数的函数对象。例如：

```
class Person {
public:
void print () const;
... };
```

```
const std::vector<Person> coll;
...
```

```
// call member function print() for each person
std::for_each (coll.begin(), coll.end(),
std::mem_fun_ref (&Person::print));
```

请注意，mem_fun_ref() 和 mem_fun() 调用的成员函数以及作为参数传递给 bind1st() 或 bind2nd() 的成员函数必须是常量成员函数。

7 这些成员函数适配器使用辅助类 mem_fun_t、mem_fun_ref_t、const_mem_fun_t、const_mem_fun_ref_t、mem_fun1_t、mem_fun1_ref_t、const_mem_fun1_t 和 const_mem_fun1_ref_t。

## 10.3 使用 Lambda

如第 3.1.10 节（第 28 页）所述，lambda 是随 C++11 引入的。它们提供了一种强大且非常方便的方式来提供局部功能，尤其是用于指定算法和成员函数的细节。虽然 lambda 是语言特性，但它们对 C++ 标准库的使用如此重要，以至于我将在这里详细介绍一些内容。

如第 6.9 节（第 229 页）所述，lambda 在使用 STL 时为 C++ 提供了显著改进，因为现在你有一种直观、易读的方式将个别行为传递给算法和容器成员函数。如果你需要将特定行为传递给算法，只需在需要的地方像指定任何其他函数一样指定它即可。

演示 lambda 使用的最佳方式是通过示例，尤其是在对比不使用 lambda 的相应代码时。在以下小节中，我提供了一些之前用其他函数对象和适配器（如 bind()）引入的功能示例。

### 10.3.1 Lambda 与绑定器

例如，fo/bind1.cpp 在第 10.2.2 节（第 488 页）中介绍。当使用 lambda 时，相应代码如下所示：

```
// fo/lambda1.cpp

#include <iostream>

int main()
{
    auto plus10 = [] (int i) {
        return i+10;
    };

    std::cout << "+10:  " << plus10(7) << std::endl;

    auto plus10times2 = [] (int i) {
        return (i+10)*2;
    };

    std::cout << "+10 *2: " << plus10times2(7) << std::endl;

    auto pow3 = [] (int i) {
        return i*i*i;
    };

    std::cout << "***x:   " << pow3(7) << std::endl;

    auto inversDivide = [] (double d1, double d2) {
        return d2/d1;
    };

    std::cout << "invidiv: " << inversDivide(49,7) << std::endl;
}
