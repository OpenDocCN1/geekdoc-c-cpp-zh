

## 序列容器：deque

本节介绍 **deque** 序列容器。术语 **deque** 代表双端队列。Deque 容器被实现为动态数组，使得元素可以在两端插入。因此，**deque** 可以向两个方向扩展。元素也可以在中间插入。在开头或结尾插入元素很快；然而，在中间插入元素很耗时，因为队列中的元素需要移动。

定义 **deque** 容器的类名为 **deque**。类 **deque** 的定义，以及用于在 **deque** 对象上实现各种操作的函数，也包含在头文件 **deque** 中。因此，要在程序中使用 **deque** 容器，程序必须包含以下语句：

```
#include <deque>
```

**class deque** 包含多个构造函数。因此，在声明 **deque** 对象时，可以以多种方式对其进行初始化，如表 21-7 所述。

### 表 21-7 声明 deque 对象的各种方式

| 语句 | 描述 |
|---|---|
| `deque<elementType> deq;` | 创建一个空的 **deque** 容器 **deq**。（调用默认构造函数。） |
| `deque<elementType> deq(otherDeq);` | 创建 **deque** 容器 **deq** 并将其初始化为 other**Deq** 的元素：**deq** 和 other**Deq** 为相同类型。 |
| `deque<elementType> deq(size);` | 创建大小为 **size** 的 **deque** 容器 **deq**。**deq** 使用默认构造函数进行初始化。 |
| `deque<elementType> deq(n, elm);` | 创建大小为 n 的 **deque** 容器 **deq**。**deq** 使用 n 个元素 **elm** 的副本进行初始化。 |
| `deque<elementType> deq(beg, end);` | 创建 **deque** 容器 **deq**。**deq** 初始化为范围 [**beg**, **end**) 中的元素，即范围 **beg** ... **end**-1 中的所有元素。**beg** 和 **end** 均为迭代器。 |

除了所有序列容器共有的操作（表 21-6）之外，表 21-8 描述了可用于操作 deque 容器元素的操作。实现这些操作的函数名称以粗体显示。每条语句还显示了如何使用特定函数。假设 deq 是一个 deque 容器。

### 表 21-8 可对 deque 对象执行的各种操作

| 表达式 | 描述 |
| :--- | :--- |
| deq.assign(n, elem) | 分配 n 个 elem 的副本。 |
| deq.assign(beg, end) | 分配范围 beg...end-1 中的所有元素。 |
| deq.push_front(elem) | 在 deq 开头插入 elem。 |
| deq.pop_front() | 从 deq 中删除第一个元素。 |
| deq.at(index) | 返回由 index 指定位置的元素。 |
| deq[index] | 返回由 index 指定位置的元素。 |
| deq.front() | 返回第一个元素。（不检查容器是否为空。） |
| deq.back() | 返回最后一个元素。（不检查容器是否为空。） |

示例 21-7 说明了如何在程序中使用 deque 容器。

### 示例 21-7

```
//deque Example
#include <iostream>
#include <deque>
#include <algorithm>
#include <iterator>

using namespace std;

int main()
{
    deque<int> intDeq;
    ostream_iterator<int> screen(cout, " ");   //Line 2

    intDeq.push_back(13);                      //Line 3
    intDeq.push_back(75);                      //Line 4
    intDeq.push_back(28);                      //Line 5
    intDeq.push_back(35);                      //Line 6

    cout << "Line 7: intDeq: ";                //Line 7
    copy(intDeq.begin(), intDeq.end(), screen); //Line 8
    cout << endl;                              //Line 9

    intDeq.push_front(0);                      //Line 10
    intDeq.push_back(100);                     //Line 11

    cout << "Line 12: After adding two more "  //Line 12
         << "elements, one at the front " << endl
         << " and one at the back, intDeq: ";   //Line 12
    copy(intDeq.begin(), intDeq.end(), screen); //Line 13
    cout << endl;                              //Line 14

    intDeq.pop_front();                        //Line 15
    intDeq.pop_front();                        //Line 16

    cout << "Line 17: After removing the first " //Line 17
         << "two elements, " << endl
         << " intDeq: ";                       //Line 17
    copy(intDeq.begin(), intDeq.end(), screen); //Line 18
    cout << endl;                              //Line 19

    intDeq.pop_back();                         //Line 20
    intDeq.pop_back();                         //Line 21

    cout << "Line 22: After removing the last " //Line 22
         << "two elements, " << endl
         << " intDeq: ";                       //Line 22
    copy(intDeq.begin(), intDeq.end(), screen); //Line 23
    cout << endl;                              //Line 24

    deque<int>::iterator deqIt;                //Line 25

    deqIt = intDeq.begin();                    //Line 26
    ++deqIt;                                   //deqIt points to the second element //Line 27

    intDeq.insert(deqIt, 444);                 //Insert 444 at the location deqIt //Line 28

    cout << "Line 29: After inserting 444, "
         << " intDeq: ";
    copy(intDeq.begin(), intDeq.end(), screen); //Line 29
    cout << endl; //Line 30
    intDeq.assign(2, 45); //Line 32
    cout << "Line 33: After assigning two "
         << "copies of 45, intDeq: ";
    copy(intDeq.begin(), intDeq.end(), screen); //Line 34
    cout << endl; //Line 35
    intDeq.push_front(-10); //Line 36
    intDeq.push_back(-999); //Line 37
    cout << "Line 38: After inserting two "
         << "elements, one at the front " << endl
         << " and one at the back, intDeq: "; //Line 38
    copy(intDeq.begin(), intDeq.end(), screen); //Line 39
    cout << endl; //Line 40
    return 0;
}
```

### 示例运行：

```
Line 7: intDeq: 13 75 28 35
Line 12: After adding two more elements, one at the front
and one at the back, intDeq: 0 13 75 28 35 100
Line 17: After removing the first two elements,
intDeq: 75 28 35 100
Line 22: After removing the last two elements,
intDeq: 75 28
Line 29: After inserting 444, intDeq: 75 444 28
Line 33: After assigning two copies of 45, intDeq: 45 45
Line 38: After inserting two elements, one at the front
and one at the back, intDeq: -10 45 45 -999
```

第 1 行的语句声明一个类型为 int 的 deque 容器 intDeq；也就是说，intDeq 的所有元素均为 int 类型。第 2 行的语句将 screen 声明为初始化为标准输出设备的 ostream 迭代器。第 3 至 6 行的语句使用 push_back 操作将四个数字——13、75、28 和 35——插入 intDeq。第 8 行的语句输出 intDeq 的元素。在输出中，请参见标记为 Line 7 的行，它包含第 7 至 9 行语句的输出。

第 10 行的语句在 intDeq 开头插入 0；第 11 行的语句在 intDeq 结尾插入 100。第 13 行的语句输出修改后的 intDeq。

第 15 和 16 行的语句使用函数 pop_front 删除 intDeq 的前两个元素；第 18 行的语句输出修改后的 intDeq。第 20 和 21 行的语句使用函数 pop_back 删除 intDeq 的最后两个元素，第 23 行的语句输出修改后的 intDeq。

第 25 行的语句将 deqIt 声明为处理所有元素类型为 int 的 deque 容器的 deque 迭代器。第 26 行语句执行后，deqIt 指向 intDeq 的第一个元素。第 27 行的语句将 deqIt 推进到 intDeq 的下一个元素。第 28 行的语句在 deqIt 指定的位置将 444 插入 intDeq。第 30 行的语句输出 intDeq。

第 32 行的语句将两个 45 的副本分配给 intDeq。第 32 行语句执行后，intDeq 的旧元素被删除，intDeq 现在仅包含两个 45 的副本。第 34 行语句的输出说明了这一点。在输出中，请参见标记为 Line 33 的行，它包含程序第 33 至 35 行语句的输出。

其余语句的含义不言自明。

## 序列容器：list

本节介绍序列容器 list。List 容器被实现为双向链表。因此，list 中的每个元素都指向其直接前驱和直接后继（第一个和最后一个元素除外）。回想一下，链表不是随机访问数据结构，例如数组。因此，要访问 list 中的第五个元素，必须先遍历前四个元素。

包含类 list 定义的类名为 list。类 list 的定义，以及用于在 list 上实现各种操作的函数定义，都包含在头文件 list 中。因此，要在程序中使用 list，程序必须包含以下语句：

```
#include <list>
```

与其他容器类一样，类 list 包含多个构造函数。因此，在声明 list 对象时，可以以多种方式对其进行初始化，如表 21-9 所述。

