

## DISPLAY 18.9 队列模板类（第 2 部分，共 2 部分）

| 方法 | 描述 |
|---|---|
| q.front() | 返回队列首元素的可变引用。 |
| q.back() | 返回队列尾元素的可变引用。 |
| q.push(Element) | 将 Element 添加到队列尾部。 |
| q.pop() | 移除队列的首元素。请注意，pop 是一个 void 函数。它不返回被移除的元素。 |
| q1 == q2 | 如果 q1.size() == q2.size() 且 q1 的每个元素都等于 q2 中对应的元素，则返回 true；否则返回 false。 |

队列模板类还具有默认构造函数、拷贝构造函数，以及接受任意顺序容器类对象并用序列中的元素初始化栈的构造函数。它还具有返回所有存储以供回收的析构函数，以及行为良好的赋值运算符。

## DISPLAY 18.10 使用栈模板类的程序（第 1 部分，共 2 部分）

```
//Program to demonstrate the use of the stack template class from the STL.
#include <iostream>
#include <stack>
using std::cin;
using std::cout;
using std::endl;
using std::stack;

int main()
{
    stack<char> s;

    cout << "Enter a line of text:\n";
    char next;
    cin.get(next);
    while (next != '\n')
    {
        s.push(next);
        cin.get(next);
    }

    cout << "Written backward that is:\n";
    while ( !s.empty() )
    {
        cout << s.top();
        s.pop();
    }
    cout << endl;
    return 0;
}
```

## 示例对话

```
Enter a line of text:
straw
Written backward that is:
warts
```

## 自我测试练习

- 11. 栈模板适配器类具有什么类型的迭代器（前向、双向或随机访问）？
- 12. 队列模板适配器类具有什么类型的迭代器（前向、双向或随机访问）？
- 13. 如果 s 是 stack<char>，s.pop() 返回值的类型是什么？

## 关联容器 set 和 map

关联容器本质上是非常简单的数据库。它们存储数据，例如结构体或任何其他类型的数据。每个数据项都有一个相关的值，称为其键。例如，如果数据是包含员工记录的结构体，则键可能是员工的社会安全号码。项目是基于键检索的。键类型和要存储的数据类型之间不必有任何关系，尽管它们通常是相关的。一种非常简单的情况是每个数据项都是其自身的键。例如，在 set 中，每个元素都是其自身的键。

从某种意义上说，set 模板类是你能想象到的最简单的容器。它存储不重复的元素。第一次插入会将元素放入 set 中。第一次之后的额外插入没有效果，因此没有元素会出现多次。每个元素都是其自身的键；基本上，你只需添加或删除元素，并询问某个元素是否在 set 中即可。与所有 STL 类一样，set 模板类的编写目标是效率。为了高效工作，set 对象会将其值按排序顺序存储。你可以按以下方式指定存储元素所用的顺序：

```
set<T, Ordering> s;
```

Ordering 应该是一个行为良好的排序关系，它接受两个类型为 T 的参数并返回一个 bool 值。T 是存储元素的类型。如果未指定排序，则假设排序为 < 关系运算符。有关 set 模板类的一些基本细节在 DISPLAY 18.11 中给出。展示如何使用模板类 set 的一些成员函数的简单示例在 DISPLAY 18.12 中给出。

map 本质上是一组有序对所给出的函数。对于出现在对中的每个值 first，最多只有一个值 second，使得对 (first, second) 在 map 中。模板类 map 在 STL 中实现 map 对象。例如，如果要为每个字符串名称分配一个唯一编号，可以按以下方式声明 map 对象：

```
map<string, int> number_map;
```

对于称为键的字符串值，number_map 对象可以关联一个唯一的 int 值。

将 map 视为关联数组是另一种思考方式。传统数组将数值索引映射到值。例如，a[10] = 5 会将数字 5 存储在索引 10 处。关联数组允许你使用所选的数据类型定义自己的索引。例如，numberMap["c++"] = 5 会将整数 5 与字符串 "c++" 关联。为方便起见，定义了 [] 方括号运算符，允许你使用类似数组的表示法来访问 map，当然，如果你愿意，也可以使用 insert 或 find 方法。

与 set 对象一样，map 对象按其键值的排序顺序存储元素。你可以将键的排序作为尖括号 <> 中的第三个条目指定。如果未指定排序，则使用默认排序。你可以使用的排序限制与 set 模板类允许的排序限制相同。请注意，排序仅基于键值。第二种类型可以是任何类型，且与任何排序无关。与 set 对象一样，map 对象中存储条目的排序是出于效率考虑进行的。

排序必须是严格弱序。用于实现 < 运算的大多数典型排序都是严格弱序。对于想要了解详细信息的人：严格弱序必须满足：(不可自反) Ordering(x, x) 始终为假；(反对称性) Ordering(x, y) 意味着 !Ordering(y, x)；(传递性) Ordering(x, y) 和 Ordering(y, z) 意味着 Ordering(x, z)；以及(等价性传递) 如果 x 等价于 y 且 z 等价于 x，则 z 等价于 z。如果 Ordering(x, y) 和 Ordering(y, x) 都为假，则两个元素 x 和 y 等价。

## DISPLAY 18.11 set 模板类

set 模板类详情
类型名 set<T> 或 set<T, Ordering>，用于类型为 T 的元素集合。排序用于对元素进行排序以供存储。如果未给出 Ordering，则排序为二元运算符 <。

库头文件：<set>，将定义放置在 std 命名空间中。

定义的类型包括：value_type、size_type。

迭代器：iterator、const_iterator、reverse_iterator 和 const_reverse_iterator。所有迭代器都是双向的，且不包含 const 的迭代器是可变的。begin()、end()、rbegin() 和 rend() 具有预期行为。添加或删除元素不会影响迭代器，除了位于被删除元素处的迭代器。

### 示例成员函数

| 成员函数（s 是 set 对象） | 含义 |
|---|---|
| s.insert(Element) | 将 Element 的副本插入 set 中。如果 Element 已在 set 中，则此操作无效。 |
| s.erase(Element) | 从 set 中移除 Element。如果 Element 不在 set 中，则此操作无效。 |
| s.find(Element) | 返回指向 set 中 Element 副本的可变迭代器。如果 Element 不在 set 中，则返回 s.end()。 |
| s.erase(Iterator) | 擦除迭代器位置处的元素。 |
| s.size() | 返回 set 中的元素数量。 |
| s.empty() | 如果 set 为空，则返回 true；否则返回 false。 |
| s1 == s2 | 如果两个 set 包含相同的元素，则返回 true；否则返回 false。 |

set 模板类还具有默认构造函数、拷贝构造函数，以及此处未提及的其他专用构造函数。它还具有返回所有存储以供回收的析构函数，以及行为良好的赋值运算符。

## DISPLAY 18.12 使用 set 模板类的程序

```
//Program to demonstrate use of the set template class.
#include <iostream>
#include <set>
using std::cout;
using std::endl;
using std::set;

int main()
{
    set<char> s;

    s.insert('A');
    s.insert('D');
    s.insert('B');
    s.insert('C');
    s.insert('C');
    s.insert('B');

    cout << "The set contains:\n";
    set<char>::const_iterator p;
    for (p = s.begin(); p != s.end(); p++)
        cout << *p << " ";
    cout << endl;

    cout << "Removing C.\n";
    s.erase('C');
    for (p = s.begin(); p != s.end(); p++)
        cout << *p << " ";
    cout << endl;

    return 0;
}
```

> 无论向 set 中添加多少次某个元素，set 中都只包含该元素的一个副本。

## 示例对话

```
The set contains:
A B C D
Removing C.
A B D
```

向 map 添加和检索数据的最简单方法是使用 [] 运算符。给定 map 对象 m，表达式 m[key] 将返回与 key 关联的数据元素的引用。如果 map 中不存在 key 的条目，则将使用数据元素的默认值创建一个新条目。

