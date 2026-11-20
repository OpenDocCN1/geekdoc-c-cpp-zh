

## 二分查找（作用于有序范围）

| 名称 | 描述 |
| --- | --- |
| lower_bound | 获取下界迭代器 |
| upper_bound | 获取上界迭代器 |
| equal_range | 获取相等元素的子范围 |
| binary_search | 测试值是否存在于有序范围中 |

## 集合操作（作用于有序范围）

| 名称 | 描述 |
| --- | --- |
| merge | 合并有序范围 |
| inplace_merge | 合并连续的有序范围 |
| includes | 测试有序范围是否包含另一个有序范围 |
| set_union | 两个有序范围的并集 |
| set_intersection | 两个有序范围的交集 |
| set_difference | 两个有序范围的差集 |
| set_symmetric_difference | 两个有序范围的对称差集 |

## 堆操作

| 名称 | 描述 |
| --- | --- |
| is_heap | 测试范围是否为堆 |
| is_heap_until | 第一个不符合堆序的元素 |
| push_heap | 将元素压入堆范围 |
| pop_heap | 从堆范围弹出元素 |
| make_heap | 从范围构建堆 |
| sort_heap | 对堆元素进行排序 |

## 最小值/最大值

| 名称 | 描述 |
| --- | --- |
| min | 获取给定值的最小值 |
| max | 获取给定值的最大值 |
| minmax | 获取给定值的最小值和最大值 |
| min_element | 获取范围中最小的元素 |
| max_element | 获取范围中最大的元素 |
| minmax_element | 获取范围中最小和最大的元素 |
| clamp | 将值限制在一对边界值之间 |
| lexicographic_compare | 字典序小于比较 |
| is_permutation | 测试范围是否为另一个范围的排列 |
| next_permutation | 将范围转换为下一个排列 |
| prev_permutation | 将范围转换为前一个排列 |

## 数值操作

| 名称 | 描述 |
| --- | --- |
| iota | 用连续值填充范围 |
| accumulate | 累积范围中的值 |
| adjacent_difference | 计算范围的相邻差 |
| inner_product | 计算范围的内积 |
| partial_sum | 计算范围的部分和 |
| reduce | 类似于 accumulate，但顺序不固定 |
| exclusive_scan | 类似于 partial_sum，第 i 个和不包含第 i 个输入元素 |
| inclusive_scan | 类似于 partial_sum，第 i 个和包含第 i 个输入元素 |
| transform_reduce | 应用函子，然后无序归约 |
| transform_exclusive_scan | 应用函子，然后计算独占扫描 |
| transform_inclusive_scan | 应用函子，然后计算包含式扫描 |

## 未初始化内存上的操作

| 名称 | 描述 |
| --- | --- |
| `uninitialized_copy` | 将对象范围复制到未初始化的内存区域 |
| `uninitialized_copy_n` | 将指定数量的对象复制到未初始化的内存区域 |
| `uninitialized_fill` | 将对象复制到由范围定义的未初始化内存区域 |
| `uninitialized_fill_n` | 将对象复制到由起始位置和数量定义的未初始化内存区域 |
| `uninitialized_move` | 将对象范围移动到未初始化的内存区域 |
| `uninitialized_move_n` | 将指定数量的对象移动到未初始化的内存区域 |

## 未初始化内存上的操作（续）

| 名称 | 描述 |
| --- | --- |
| `uninitialized_default_construct` | 在由范围定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_default_construct_n` | 在由起始位置和数量定义的未初始化内存区域中通过默认初始化构造对象 |
| `uninitialized_value_construct` | 在由范围定义的未初始化内存区域中通过值初始化构造对象 |
| `uninitialized_value_construct_n` | 在由起始位置和数量定义的未初始化内存区域中通过值初始化构造对象 |
| `destroy_at` | 销毁给定地址处的对象 |
| `destroy` | 销毁对象范围 |
| `destroy_n` | 销毁范围中指定数量的对象 |

## 其他数值算法

| 名称 | 描述 |
| --- | --- |
| gcd | 计算两个整数的最大公约数 |
| lcm | 计算两个整数的最小公倍数 |

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <random>

int main() {
    std::vector<int> values;

    int x;
    while (std::cin >> x) { values.push_back(x); }

    std::cout << "zero count: " << std::count(
        values.begin(), values.end(), 0) << '\n';

    std::default_random_engine engine;
    std::shuffle(values.begin(), values.end(), engine);
    std::cout << "random order:";
    for (auto i : values) { std::cout << ' ' << i; }
    std::cout << '\n';

    std::sort(values.begin(), values.end());
    std::cout << "sorted order:";
    for (auto i : values) { std::cout << ' ' << i; }
    std::cout << '\n';
}
```

- 考虑 std::transform 函数模板：

```cpp
template <class InputIterator, class OutputIterator,
class UnaryOperator>
OutputIterator transform(InputIterator first,
InputIterator last, OutputIterator result,
UnaryOperator op);
```

- 将 op 应用于范围 [first,last) 中的每个元素，并将每个返回值存储在从 result 开始的范围中

- std::transform 可能写作：

```cpp
template <class InputIterator, class OutputIterator,
class UnaryOperator>
OutputIterator transform(InputIterator first,
InputIterator last, OutputIterator result,
UnaryOperator op) {
while (first != last) {
*result = op(*first);
++first;
++result;
}
return result;
}
```

- op 是可以使用函数调用语法的实体（即，函数或函子）

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

struct MultiplyBy { // Functor class
 MultiplyBy(double factor) : factor_(factor) {}
 double operator()(double x) const
 {return factor_ * x;}
 private:
 double factor_; // multiplicative factor
};

int main() {
 MultiplyBy mb(2.0);
 std::vector v{1.0, 2.0, 3.0};
 // v contains 1 2 3
 std::transform(v.begin(), v.end(), v.begin(), mb);
 // v contains 2 4 6
 for (auto i : v) {std::cout << i << '\n';}
}
```

## 第 2.8.2 节

## std::array 类模板

一维数组类型，数组大小在编译时固定

数组声明为：

```
template <class T, std::size_t N>
class array;
```

T：数组中元素的类型

N：数组中元素的数量

以下内容仅旨在提供 array 的概述

有关 array 的更多详细信息，请参见：

- http://en.cppreference.com/w/cpp/container/array
- http://www.cplusplus.com/reference/stl/array

| 成员类型 | 描述 |
| --- | --- |
| `value_type` | `T`（即，元素类型） |
| `size_type` | 用于测量大小的类型（即，`std::size_t`） |
| `difference_type` | 用于测量距离的类型（即，`std::ptrdiff_t`） |
| `reference` | `value_type&` |
| `const_reference` | `const` `value_type&` |
| `pointer` | `value_type*` |
| `const_pointer` | `const` `value_type*` |
| `iterator` | **随机访问** 迭代器类型 |
| `const_iterator` | `const` **随机访问** 迭代器类型 |
| `reverse_iterator` | 反向迭代器类型（即，`reverse_iterator<iterator>`） |
| `const_reverse_iterator` | `const` 反向迭代器类型（即，`reverse_iterator<const_iterator>`） |

## 构造、析构和赋值

| 成员名称 | 描述 |
| --- | --- |
| constructor | 初始化数组 |
| destructor | 销毁数组的每个元素 |
| operator= | 用另一个数组的对应元素覆盖数组的每个元素 |

## 迭代器

| 成员名称 | 描述 |
| --- | --- |
| begin | 返回指向开头的迭代器 |
| end | 返回指向末尾的迭代器 |
| cbegin | 返回指向开头的常量迭代器 |
| cend | 返回指向末尾的常量迭代器 |
| rbegin | 返回指向开头的反向迭代器 |
| rend | 返回指向末尾的反向迭代器 |
| crbegin | 返回指向开头的常量反向迭代器 |
| crend | 返回指向末尾的常量反向迭代器 |

## 容量

| 成员名称 | 描述 |
| --- | --- |
| empty | 测试数组是否为空 |
| size | 返回大小 |
| max_size | 返回最大大小 |

## 元素访问

| 成员名称 | 描述 |
| --- | --- |
| operator[] | 访问元素（无边界检查） |
| at | 访问元素（带边界检查） |
| front | 访问第一个元素 |
| back | 访问最后一个元素 |
| data | 返回指向元素数据起始位置的指针 |

## 修改器

| 成员名称 | 描述 |
| --- | --- |
| fill | 用指定值填充容器 |
| swap | 交换两个数组的内容 |

