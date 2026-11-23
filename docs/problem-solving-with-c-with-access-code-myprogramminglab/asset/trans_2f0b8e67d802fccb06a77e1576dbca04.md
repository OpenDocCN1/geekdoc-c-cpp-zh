

## 常量迭代器和可变迭代器

正向迭代器、双向迭代器和随机访问迭代器这几类可进一步细分为两类：常量迭代器和可变迭代器，具体取决于解引用运算符与迭代器的交互方式。

使用常量迭代器时，解引用运算符生成元素的只读版本。

对于常量迭代器 p，你可以使用 *p（例如，将其赋值给变量或输出到屏幕），但不能通过将其赋值给 *p 等方式更改容器中的元素。

对于可变迭代器 p，可以给 *p 赋值，这将更改容器中对应的元素。

vector 的迭代器是可变的，如显示 18.1 中的以下行所示：

```cpp
cout << "Setting entries to 0\n";
for (p = container.begin(); p != container.end(); p++)
    *p = 0;
```

如果容器只有常量迭代器，则无法为该容器获取可变迭代器。

但是，如果容器有可变迭代器且你想要该容器的常量迭代器，则可以获取。

如果你打算让代码不更改容器中的元素，可能希望使用常量迭代器作为一种错误检查手段。

例如，以下代码将为名为 container 的 vector 容器生成一个常量迭代器：

```cpp
std::vector<char>::const_iterator p = container.begin();
```

或等价地

```cpp
using std::vector<char>::const_iterator;
const_iterator p = container.begin();
```

以这种方式声明 p 后，以下代码将产生错误消息：

```cpp
*p = 'Z';
```

例如，如果将 Display 18.2 中的 vector<int>::iterator p; 改为

```cpp
vector<int>::const_iterator p;
```

Display 18.2 的行为将完全相同。

但是，类似的更改在 Display 18.1 中不会奏效，因为 Display 18.1 程序中的以下行：

```cpp
*p = 0;
```

请注意，const_iterator 是一个类型名，而 constant iterator 是一种迭代器的名称。但是，每个名为 const_iterator 的类型的迭代器都将是一个常量迭代器。

### 常量迭代器

常量迭代器是一种不允许你更改其位置处元素的迭代器。

## 反向迭代器

有时你希望按逆序遍历容器中的元素。

如果你有一个具有双向迭代器的容器，你可能会想尝试

```cpp
vector<int>::iterator p;
for (p = container.end(); p != container.begin(); p--)
cout << *p << " ";
```

这段代码可以编译，你在某些系统上可能能让类似这样的代码工作，但这里有根本性的问题：container.end() 不是常规迭代器，而只是一个哨兵，container.begin() 也不是哨兵。

幸运的是，有一种简单的方法可以实现你的目的。

对于具有双向迭代器的容器，有一种使用称为反向迭代器的迭代器来反转一切的方法。

以下代码可以正常工作：

```cpp
vector<int>::reverse_iterator rp;
for (rp = container.rbegin(); rp != container.rend(); rp++)
cout << *rp << " ";
```

成员函数 rbegin() 返回位于最后一个元素的迭代器。

成员函数 rend() 返回一个标记反向顺序中元素“结束”的哨兵。

请注意，对于 reverse_iterator 类型的迭代器，递增运算符 ++ 会向后移动遍历元素。

换句话说，-- 和 ++ 的含义互换了。

显示 18.3 中的程序演示了反向迭代器。

### 反向迭代器

反向迭代器可以用于遍历容器的所有元素，前提是该容器具有双向迭代器。

一般方案如下：

STL_Container::type::reverse_iterator rp;
for (rp = c.rbegin(); rp != c.rend(); rp++)
Process_AT_Location(rp);

对象 c 是一个具有双向迭代器的容器类。

## 显示 18.3 反向迭代器

```cpp
//Program to demonstrate a reverse iterator.
#include <iostream>
#include <vector>
using std::cout;
using std::endl;
using std::vector;
int main()
{
   vector<char> container;
   container.push_back('A');
   container.push_back('B');
   container.push_back('C');
   cout << "Forward:\n";
   vector<char>::iterator p;
   for (p = container.begin(); p != container.end(); p++)
      cout << *p << " ";
   cout << endl;
   cout << "\nReverse:\n";
   vector<char>::reverse_iterator rp;
   for (rp = container.rbegin(); rp != container.rend(); rp++)
      cout << *rp << " ";
   cout << endl;
   return 0;
}
```

## 示例对话

Forward:
A B C
Reverse:
C B A

reverse_iterator 类型也有一个常量版本，名为 const_reverse_iterator。

## 其他类型的迭代器

本书不涉及其他几种迭代器。

简言之，你可能会遇到的两种迭代器是输入迭代器（本质上是可与输入流一起使用的正向迭代器）和输出迭代器（本质上是可与输出流一起使用的正向迭代器）。

有关更多详细信息，你需要查阅更高级的参考资料。

## 自测练习

- 5. 假设向量 v 按顺序包含字母 'A'、'B'、'C' 和 'D'。以下代码的输出是什么？

```cpp
vector<char>::reverse_iterator i = v.rbegin();
i++;
i++;
cout << *i << " ";
i--;
cout << *i << " ";
```

- 6. 假设你想运行以下代码，其中 v 是一个 int 向量：

```cpp
for (p = v.begin(); p != v.end(); p++)
    cout << *p << " ";
```

以下哪些是声明 p 的可能方式？

```cpp
std::vector<int>::iterator p;
std::vector<int>::const_iterator p;
```

## 18.2 容器

> 把所有鸡蛋放在一个篮子里，并
> —看好那个篮子。
> 马克·吐温，《傻瓜威尔逊》

STL 的容器类是用于保存数据的不同种类的数据结构，例如列表、队列和栈。

每个都是带有参数的模板类，用于指定要存储的特定数据类型。

例如，你可以指定一个列表为 int 列表、double 列表、string 列表，或任何你希望的类或结构体类型。

每个容器模板类可能有自己专门的访问器和修改器函数，用于向容器添加数据和从容器中删除数据。

不同的容器类可能有不同种类的迭代器。

例如，一个容器类可能有双向迭代器，而另一个容器类可能只有正向迭代器。

但是，无论何时定义，迭代器运算符和成员函数 begin() 和 end() 对所有 STL 容器类都有相同的含义。

## 显示 18.4 两种列表

| | slist | list |
|---|---|---|
| 描述 | 单链表 | 双链表 |
| 运算符 | 已定义 ++，未定义 -- | ++ 和 -- 均已定义 |

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_979_0.png)

## 顺序容器

顺序容器将其数据项排列成一个列表，使得存在第一个元素、下一个元素，依此类推，直到最后一个元素。

我们在第 13 章中讨论的链表是一种列表的示例。

我们在第 13 章中讨论的列表有时被称为单链表，因为一个位置到另一个位置只有一个链接。

STL 没有对应于这种单链表的容器，尽管某些实现确实提供了它们的实现，通常名为 slist。

STL 中最简单的列表是双链表，即名为 list 的模板类。

这两种列表之间的区别在显示 18.4 中有所说明。

显示 18.4 中的列表按顺序包含三个整数值 1、2 和 3。

这两个列表的类型分别是 slist<int> 和 list<int>。

该显示还指示了迭代器 begin() 和 end() 的位置。

我们尚未告诉你如何将整数输入到列表中。

在显示 18.4 中，我们将单链表和双链表绘制为第 14 章讨论过的节点和指针形式。

STL 类 list 和非标准类 slist 可能（或可能不会）以这种方式实现。

