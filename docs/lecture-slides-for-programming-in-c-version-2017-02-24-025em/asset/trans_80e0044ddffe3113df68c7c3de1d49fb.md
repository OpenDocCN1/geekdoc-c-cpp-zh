

## 修改序列操作

| 名称 | 描述 |
| :--- | :--- |
| copy | 复制元素范围 |
| copy_if | 复制范围中特定元素 |
| copy_n | 复制 n 个元素 |
| copy_backward | 向后复制元素范围 |
| move | 移动元素范围 |
| move_backward | 向后移动元素范围 |
| swap | 交换两个对象的值（在 utility 头文件中） |
| swap_ranges | 交换两个范围的值 |
| iter_swap | 交换由两个迭代器引用的对象的值 |
| transform | 对范围应用函数 |
| replace | 替换范围中的值 |
| replace_if | 替换范围中的值（按条件） |
| replace_copy | 复制范围并替换值 |
| replace_copy_if | 复制范围并替换值 |

## 修改序列操作（续）

| 名称 | 描述 |
| :--- | :--- |
| fill | 用值填充范围 |
| fill_n | 用值填充序列 |
| generate | 使用函数为范围生成值 |
| generate_n | 使用函数为序列生成值 |
| remove | 从范围中移除值（通过移动元素） |
| remove_if | 从范围中移除元素（通过移动元素） |
| remove_copy | 复制范围并移除值 |
| remove_copy_if | 复制范围并移除值 |
| unique | 移除范围中连续重复项 |
| unique_copy | 复制范围并移除重复项 |
| reverse | 反转范围 |
| reverse_copy | 复制并反转范围 |
| rotate | 旋转范围中的元素 |
| rotate_copy | 复制并旋转范围中的元素 |
| shuffle | 随机重排范围中的元素 |

## 函数（续 3）

### 分区操作

| 名称 | 描述 |
| :--- | :--- |
| is_partitioned | 测试范围是否由谓词分区 |
| partition | 将范围分为两部分 |
| partition_copy | 将范围分区并复制为两部分 |
| stable_partition | 将范围分为两部分（稳定顺序） |
| partition_point | 获取分区点 |

### 排序

| 名称 | 描述 |
| :--- | :--- |
| is_sorted | 测试范围是否已排序 |
| is_sorted_until | 查找范围中第一个未排序的元素 |
| sort | 对范围中的元素排序 |
| stable_sort | 对范围中的元素排序，保留等价元素的顺序 |
| partial_sort | 部分排序范围中的元素 |
| partial_sort_copy | 复制并部分排序范围 |
| nth_element | 对范围中的元素排序 |

## 二分查找（作用于已排序范围）

| 名称 | 描述 |
| :--- | :--- |
| lower_bound | 获取指向下界的迭代器 |
| upper_bound | 获取指向上界的迭代器 |
| equal_range | 获取相等元素的子范围 |
| binary_search | 测试值是否存在于已排序范围中 |

## 集合操作（作用于已排序范围）

| 名称 | 描述 |
| :--- | :--- |
| merge | 合并已排序范围 |
| inplace_merge | 合并连续的已排序范围 |
| includes | 测试已排序范围是否包含另一个已排序范围 |
| set_union | 两个已排序范围的并集 |
| set_intersection | 两个已排序范围的交集 |
| set_difference | 两个已排序范围的差集 |
| set_symmetric_difference | 两个已排序范围的对称差集 |

## 堆操作

| 名称 | 描述 |
| :--- | :--- |
| is_heap | 测试范围是否为堆 |
| is_heap_until | 第一个不符合堆顺序的元素 |
| push_heap | 将元素压入堆范围 |
| pop_heap | 从堆范围中弹出元素 |
| make_heap | 从范围构建堆 |
| sort_heap | 对堆中的元素排序 |

## 最小值/最大值

| 名称 | 描述 |
| :--- | :--- |
| min | 获取给定值中的最小值 |
| max | 获取给定值中的最大值 |
| minmax | 获取给定值中的最小值和最大值 |
| min_element | 获取范围中的最小元素 |
| max_element | 获取范围中的最大元素 |
| minmax_element | 获取范围中的最小元素和最大元素 |
| lexicographic_compare | 字典序小于比较 |
| is_permutation | 测试范围是否为另一个范围的排列 |
| next_permutation | 将范围转换为下一个排列 |
| prev_permutation | 将范围转换为上一个排列 |

## 数值操作

| 名称 | 描述 |
| :--- | :--- |
| iota | 用连续值填充范围 |
| accumulate | 累积范围中的值 |
| adjacent_difference | 计算范围的相邻差 |
| inner_product | 计算范围的内积 |
| partial_sum | 计算范围的部分和 |

```
#include <iostream>
#include <vector>
#include <algorithm>
#include <random>

int main() {
    std::vector<int> values;

    int x;
    while (std::cin >> x) {values.push_back(x);}

    std::cout << "zero count: " << std::count (
        values.begin(), values.end(), 0) << '\n';

    std::default_random_engine engine;
    std::shuffle(values.begin(), values.end(), engine);
    std::cout << "random order:";
    for (auto i : values) {std::cout << ' ' << i;}
    std::cout << '\n';

    std::sort(values.begin(), values.end());
    std::cout << "sorted order:";
    for (auto i : values) {std::cout << ' ' << i;}
    std::cout << '\n';
}
```

- 考虑 std::transform 函数模板：

```
template <class InputIterator, class OutputIterator,
class UnaryOperator>
OutputIterator transform(InputIterator first,
InputIterator last, OutputIterator result,
UnaryOperator op);
```

- 将 op 应用于范围 [first,last) 中的每个元素，并将每个返回值存储在从 result 开始的范围中

- std::transform 可能写作：

```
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

- op 是可以使用函数调用语法的实体（即函数或仿函数）

## 仿函数示例

```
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
    std::vector<double> v{1.0, 2.0, 3.0};
    // v contains 1 2 3
    std::transform(v.begin(), v.end(), v.begin(), mb);
    // v contains 2 4 6
    for (auto i : v) {std::cout << i << '\n';}
}
```

## 第 2.8.2 节

### *vector* 类模板

- 动态大小的一维数组类型，其中数组元素类型和存储分配器由模板参数指定

- vector 声明为：

```
template <class T, class Allocator = allocator<T>>
class vector;
```

- T：vector 中元素的类型

- Allocator：用于处理存储分配的对象类型（除非需要自定义存储分配器，否则使用默认 allocator<T>）

- 以下内容仅旨在提供 vector 的概述

- 有关 vector 的更多详细信息，请参见：

  - http://www.cplusplus.com/reference/stl/vector

  - http://en.cppreference.com/w/cpp/container/vector

### 成员类型

| 成员类型 | 描述 |
| :--- | :--- |
| value_type | T（即元素类型） |
| allocator_type | Allocator（即分配器） |
| size_type | 用于测量大小的类型（通常是无符号整型） |
| difference_type | 用于测量距离的类型（通常是有符号整型） |
| reference | value_type& |
| const_reference | const value_type& |
| pointer | allocator_traits<Allocator>::pointer |
| const_pointer | allocator_traits<Allocator>::const_pointer |
| iterator | 随机访问迭代器类型 |
| const_iterator | 常量随机访问迭代器类型 |
| reverse_iterator | 反向迭代器类型（reverse_iterator<iterator>） |
| const_reverse_iterator | 常量反向迭代器类型（reverse_iterator<const_iterator>） |

### 构造、析构和赋值

| 成员名称 | 描述 |
| :--- | :--- |
| constructor | 构造 vector（重载） |
| destructor | 销毁 vector |
| operator= | 赋值 vector |

### 迭代器

| 成员名称 | 描述 |
| :--- | :--- |
| begin | 返回指向开头的迭代器 |
| end | 返回指向结尾的迭代器 |
| cbegin | 返回指向开头的常量迭代器 |
| cend | 返回指向结尾的常量迭代器 |
| rbegin | 返回指向开头的反向迭代器 |
| rend | 返回指向结尾的反向迭代器 |
| crbegin | 返回指向开头的常量反向迭代器 |
| crend | 返回指向结尾的常量反向迭代器 |

