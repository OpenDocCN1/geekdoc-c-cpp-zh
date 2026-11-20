
list 容器中的元素可以随机或在列表容器中的指定位置访问，而 deque 容器允许随机或在 deque 容器中的指定位置访问 deque 容器的元素。STL deque 容器类的头文件是 <deque>。deque 由关键字 deque 表示。deque 容器类的一般声明如下：

```
deque <data_type> Deque_name;
```

## deque 容器的成员函数

STL deque 容器类提供了以下内置函数，用于对 deque 容器执行不同操作：

| 函数 | 描述和声明 |
| :--- | :--- |
| push_back() | 该函数用于在 deque 容器的当前最后一个元素之后向 deque 容器末尾添加一个元素，并使 deque 容器的大小增加 1。其一般声明如下：<br><br>void push_back(element);<br><br>该函数接受一个参数 element，用于指定要添加到 deque 容器末尾的元素。 |
| push_front() | 该函数用于在 deque 容器的当前第一个元素之前向 deque 容器开头添加一个元素，并使 deque 容器的大小增加一个位置。其一般声明如下：<br><br>void push_front(element);<br><br>该函数接受一个参数 element，用于指定要添加到 deque 容器开头的元素。 |
| pop_back() | 该函数用于删除 deque 容器的最后一个元素，并使其大小减一。其一般声明为：void pop_back(); |
| pop_front() | 该函数用于删除 deque 容器的第一个元素，并使其大小减一。其一般声明为：void pop_front(); |
| begin() | 该函数用于返回指向 deque 容器第一个元素的迭代器引用。其一般声明为：iterator begin(); |
| end() | 该函数用于返回指向 deque 容器最后一个元素的迭代器引用。其一般声明为：iterator end(); |
| size() | 该函数用于返回 deque 容器的元素数量或大小。其一般声明为：unsigned int size(void); 该函数返回一个无符号整数值，用于指定 deque 容器的大小。 |
| resize() | 该函数用于修改 deque 容器的大小。它在程序运行时在初始声明后增加或减少 deque 容器的大小。其一般声明为：resize(unsigned int new_size); 该函数接受一个参数 new_size，用于指定 deque 容器的新大小。 |

**empty()**: 该函数用于检查 deque 容器是否为空。它返回一个布尔值，即 true 或 false。如果 deque 容器为空，则该函数返回 true 或非零值，否则该函数返回 false 或零。其一般声明为：bool empty();

**front()**: 该函数用于返回指向 deque 容器第一个元素的引用。其一般声明为：data_type front(); 返回类型 data_type 指定 deque 容器元素的类型。

**back()**: 该函数用于返回指向 deque 容器最后一个元素的引用。其一般声明为：data_type back(); 返回类型 data_type 指定 deque 容器元素的类型。

**at()**: 该函数用于返回索引 n 处的元素并进行边界检查。其一般声明为：return_type at(type n);

**assign()**: 该函数用于向 deque 容器分配新内容并删除所有先前的内容。

**insert()**: 该函数用于在 deque 容器中插入一个元素。

**erase()**: 该函数用于从 deque 容器中删除指定元素。

| swap() | 该函数用于交换 deque 容器的元素。 |
| clear() | 该函数用于删除 deque 容器的所有元素。其一般声明为：<br>void clear(); |

## 程序 # 20

编写一个程序，使用 deque 容器的两端向其中插入元素，并在屏幕上显示它们。

### 程序

```
#include <iostream>
#include <conio.h>
#include <deque>
using namespace std;
int main()
{
deque<char> dq; //Declare a deque for character elements
deque<char>::iterator it; //Declare an iterator variable
dq.push_front('A');
dq.push_front('B');
dq.push_front('C');
dq.push_back('B');
dq.push_back('A');
for (it = dq.begin(); it != dq.end(); it++)
cout << *it << " ";
return 0;
}
```

该程序的输出如下：

C B A B A

## 关联容器

关联容器是 STL 内置模板容器类，用于以非线性顺序存储元素或对象。这些容器以排序顺序在非连续内存位置中存储元素。关联容器像树一样排列元素。当向关联容器插入新元素时，关联容器会将输入的元素存储在保持排序顺序的位置。它们允许快速检索元素。使用特殊指定的键来搜索、更新和删除关联容器的元素。这些容器进一步分为以下几种类型：

- Set 容器
- Multiset 容器
- Map 容器
- Multimap 容器

## Set 容器

它是一个存储唯一元素的关联容器类。Set 容器不允许重复或重复的元素或对象，并且在此容器中，每个元素或对象本身就是一个键。这意味着在 Set 容器类中，没有两个元素是相同的。Set 容器始终按从较小元素到较大元素（升序）的排序顺序存储元素。当以无序形式向 Set 容器输入元素时，Set 容器会自动将元素按升序排序。当向 Set 容器输入重复元素时，Set 容器会自动删除元素的重复项并存储唯一元素。STL Set 容器类的头文件是 <set>。Set 容器的一般声明如下：

```
set <data_type> set_name;
```

### Set 容器的成员函数

STL Set 容器类提供了以下内置函数，用于对 Set 容器执行不同操作：

| 函数 | 描述和声明 |
|---|---|
| insert() | 该函数用于在 Set 容器中插入一个元素。其一般声明为：iterator insert(iterator position, const value_type value); 该函数接受两个参数。第一个参数 position 是迭代器类型变量，指示我们要在其中插入元素的 Set 容器中的位置，第二个参数 value 是我们要插入到 Set 容器中的常量值。第二个参数 value 的类型是 value_type，指示 Set 容器中元素的类型。当该函数在 Set 容器中插入元素时，它将返回一个指示插入元素位置的迭代器。 |
| begin() | 该函数用于返回指向 Set 容器第一个元素的迭代器引用。其一般声明为：iterator begin(); |
| end() | 该函数用于返回指向 Set 容器最后一个元素的迭代器引用。其一般声明为：iterator end(); |
| clear() | 该函数用于删除 Set 容器的所有元素。其一般声明为：void clear(); |
| empty() | 该函数用于检查 Set 容器是否为空。它返回一个布尔值，即 true 或 false。如果 Set 容器为空，则该函数返回 true 或非零值，否则返回 false 或零。其一般声明为：bool empty(); |

