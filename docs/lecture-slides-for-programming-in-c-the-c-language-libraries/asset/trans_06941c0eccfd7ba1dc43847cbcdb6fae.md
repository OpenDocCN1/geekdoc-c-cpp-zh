

## 语言支持库

| 头文件 | 描述 |
| --- | --- |
| cstdlib | 运行时支持，类似于 C 中的 stdlib.h（例如，exit） |
| limits | 基本类型的属性（例如，numeric_limits） |
| exception | 异常处理支持（例如，set_terminate, current_exception） |
| initializer_list | initializer_list 类模板 |

## 诊断库

| 头文件 | 描述 |
| --- | --- |
| cassert | 断言（例如，assert） |
| stdexcept | 预定义的异常类型（例如，invalid_argument, domain_error, out_of_range） |

## 通用实用库

| 头文件 | 描述 |
| :--- | :--- |
| utility | 基本函数和类模板（例如，swap, move, pair） |
| memory | 内存管理（例如，unique_ptr, shared_ptr, addressof） |
| functional | 函数对象（例如，less, greater） |
| type_traits | 类型特征（例如，is_integral, is_reference） |
| chrono | 时钟（例如，system_clock, steady_clock, high_resolution_clock） |

## 字符串库

| 头文件 | 描述 |
| :--- | :--- |
| string | C++ 字符串类（例如，string） |
| cstring | C 风格字符串，类似于 C 中的 string.h（例如，strlen） |
| cctype | 字符分类，类似于 C 中的 ctype.h（例如，isdigit, isalpha） |

## 容器、迭代器和算法库

| 头文件 | 描述 |
|---|---|
| `array` | `array` 类 |
| `vector` | `vector` 类 |
| `deque` | `deque` 类 |
| `list` | `list` 类 |
| `set` | set 类（即，set, multiset） |
| `map` | map 类（即，map, multimap） |
| `unordered_set` | unordered set 类（即，unordered_set, unordered_multiset） |
| `unordered_map` | unordered map 类（即，unordered_map, unordered_multimap） |
| `iterator` | 迭代器（例如，reverse_iterator, back_inserter） |
| `algorithm` | 算法（例如，min, max, sort） |
| `forward_list` | `forward_list` 类 |

## 数值库

| 头文件 | 描述 |
| :--- | :--- |
| `cmath` | C 数学库，类似于 C 中的 `math.h`（例如，`sin`, `cos`） |
| `complex` | 复数（例如，`complex`） |
| `numeric` | 泛化数值运算（例如，`gcd`, `lcm`, `inner_product`） |
| `random` | 随机数生成（例如，`uniform_int_distribution`, `uniform_real_distribution`, `normal_distribution`） |

## I/O 库

| 头文件 | 描述 |
| :--- | :--- |
| iostream | iostream 对象（例如，cin, cout, cerr） |
| istream | 输入流（例如，istream） |
| ostream | 输出流（例如，ostream） |
| ios | 流的基类和其他声明（例如，ios_base, hex, fixed） |
| fstream | 文件流（例如，fstream） |
| sstream | 字符串流（例如，stringstream） |
| iomanip | 操纵符（例如，setw, setprecision） |

## 正则表达式库

| 头文件 | 描述 |
| :--- | :--- |
| regex | 正则表达式（例如，basic_regex） |

## 原子操作和线程支持库

| 头文件 | 描述 |
| :--- | :--- |
| atomic | 原子操作（例如，atomic） |
| thread | 线程（例如，thread） |
| mutex | 互斥量（例如，mutex, recursive_mutex, timed_mutex） |
| condition_variable | 条件变量（例如，condition_variable） |
| future | future（例如，future, shared_future, promise） |

## 第 2.8.1 节

### 容器、迭代器和算法

- C++ 标准库的很大一部分是称为标准模板库（STL）的类/函数模板集合
- STL 由三个基本构建块组成：
  1. 容器
  2. 迭代器
  3. 算法
- 容器存储要处理的元素（例如，vector）
- 迭代器允许访问要处理的元素（这些元素通常，但不一定，在容器中）
- 算法执行实际处理（例如，search, sort）

### 容器

- 容器：表示元素集合/序列的类
- 通常容器类是模板类
- 序列容器：每个元素都有特定位置的集合，该位置取决于插入的时间和位置
- 序列容器示例包括：
  - array（固定大小数组）
  - vector（动态大小数组）
  - list（双向链表）
- 有序/无序关联容器：元素位置取决于其值或关联键以及某些预定义的排序/哈希标准的集合
- 关联容器示例包括：
  - set（唯一键的集合，按键排序）
  - map（键值对的集合，按键排序，键唯一）

### 序列容器

| 名称 | 描述 |
| --- | --- |
| array | 固定大小数组 |
| vector | 动态大小数组 |
| deque | 双端队列 |
| forward_list | 单向链表 |
| list | 双向链表 |

### 容器适配器

| 名称 | 描述 |
| --- | --- |
| stack | 栈 |
| queue | FIFO 队列 |
| priority_queue | 优先队列 |

### 有序关联容器

| 名称 | 描述 |
| :--- | :--- |
| set | 唯一键的集合，按键排序 |
| map | 键值对的集合，按键排序，键唯一 |
| multiset | 键的集合，按键排序，允许重复键 |
| multimap | 键值对的集合，按键排序，允许重复键 |

### 无序关联容器

| 名称 | 描述 |
| :--- | :--- |
| unordered_set | 唯一键的集合，按键哈希 |
| unordered_map | 键值对的集合，按键哈希，键唯一 |
| unordered_multiset | 键的集合，按键哈希，允许重复键 |
| unordered_multimap | 键值对的集合，按键哈希，允许重复键 |

### 典型序列容器成员函数

下面列出了序列容器类通常提供的一些成员函数（其中 T 表示容器类的名称）

| 函数 | 描述 |
| --- | --- |
| `T ()` | 创建空容器（默认构造函数） |
| `T (const T&)` | 复制容器（复制构造函数） |
| `T (T&&)` | 移动容器（移动构造函数） |
| `~T` | 销毁容器（包括其元素） |
| `empty` | 测试容器是否为空 |
| `size` | 获取容器中的元素数量 |
| `push_back` | 在容器末尾插入元素 |
| `clear` | 从容器中删除所有元素 |
| `operator=` | 将一个容器的所有元素赋值给另一个容器 |
| `operator[]` | 访问容器中的元素 |

### 容器示例

```
#include <iostream>
#include <vector>

int main() {
    std::vector<int> values;

    // append elements with values 0 to 9
    for (int i = 0; i < 10; ++i) {
        values.push_back(i);
    }

    // print each element followed by space
    for (int i = 0; i < values.size(); ++i) {
        std::cout << values[i] << ' ';
    }
    std::cout << '\n';
}

/* This program produces the following output:
0 1 2 3 4 5 6 7 8 9
*/
```

### 迭代器的动机

- 不同容器在内存中以不同方式组织元素（容器中的元素）
- 希望以统一的方式访问任意容器中的元素

数组/vector 容器中元素的组织：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_512_0.png)

双向链表容器中元素的组织：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_512_1.png)

- 考虑带有 int 元素的 array/vector 容器：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_513_0.png)

- 假设我们想将容器中所有元素设置为零

- 我们可以使用如下代码：

```
// int* begin; int* end;
for (int* iter = begin; iter != end; ++iter)
    *iter = 0;
```

- 我们能否让类似的代码适用于更复杂的组织，例如双向链表？

- 可以，创建用户定义类型，提供上面使用的所有指针操作（例如，解引用、递增、比较、赋值）

- 这引出了迭代器的概念

### 迭代器

- 迭代器：允许遍历元素集合的对象，其中元素通常（但不一定）在容器中
- 迭代器支持与指针相同的许多操作
- 在某些情况下，迭代器可能实际上是指针；更常见的是，迭代器是用户定义类型
- 五种不同的迭代器类别：1) 输入，2) 输出，3) 前向，4) 双向，和 5) 随机访问
- 迭代器具有特定的功能级别，取决于类别
- 访问顺序有三种可能性之一：
  1. 前向（即，仅一个方向）
  2. 前向和后向
  3. 任意顺序（即，随机访问）
- 读/写访问有三种可能性之一：
  1. 只能读取引用的元素（一次或多次）
  2. 只能写入引用的元素（一次或多次）
  3. 可以读取和写入引用的元素（一次或多次）
- const 和 mutable（即，非 const）变体（即，分别为只读或读/写访问）

