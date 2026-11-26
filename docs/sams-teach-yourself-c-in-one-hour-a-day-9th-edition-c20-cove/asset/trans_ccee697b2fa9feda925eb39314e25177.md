

numsInPrioQ.push(5); // elements are organized in sorted order

另一方面，移除操作通过 pop() 在开头进行：

```
numsInPrioQ.pop(); // removes element at front
```

优先队列成员的用法在清单 24.6 中有所演示。

### 输入

### 清单 24.6 使用 push()、top() 和 pop() 操作优先队列

```cpp
0: #include <queue>
1: #include <iostream>
2:
3: int main()
4: {
5: using namespace std;
6:
7: priority_queue<int> numsInPrioQ;
8: cout << "Inserting {10, 5, -1, 20} into the priority_queue" << endl;
9: numsInPrioQ.push(10);
10: numsInPrioQ.push(5);
11: numsInPrioQ.push(-1);
12: numsInPrioQ.push(20);
13:
14: cout << "Deleting the " << numsInPrioQ.size() << " elements" << endl;
15: while(!numsInPrioQ.empty())
16: {
17: cout << "Deleting topmost element: " << numsInPrioQ.top() << endl;
18: numsInPrioQ.pop();
19: }
20:
21: return 0;
22: }
```

### 输出

正在将 {10, 5, -1, 20} 插入 priority_queue
正在删除 4 个元素
正在删除顶部元素: 20
正在删除顶部元素: 10
正在删除顶部元素: 5
正在删除顶部元素: -1

### 分析

清单 24.6 将示例整数插入优先队列，如第 9 至 12 行所示，然后通过 pop() 删除顶部/前端元素，如第 18 行所示。输出表明，值最大的元素位于队列顶部。因此，使用 priority_queue::pop() 实际上会删除容器中所有元素中值最大的元素，该元素也通过第 17 行的 top() 方法作为顶部值公开。由于您未提供优先级谓词，队列已自动采用降序排序元素（最高值位于顶部）。清单 24.7 演示了以 std::greater<int> 作为谓词实例化优先队列。此谓词导致队列将最小数字评估为值最大的元素，该元素随后位于优先队列的前端。

### 输入

### 清单 24.7 实例化将最小值置于顶部的优先队列

```cpp
0: #include <queue>
1: #include <iostream>
2: #include <functional>
3: int main()
4: {
5:     using namespace std;
6:
7:     // Define a priority_queue object with greater<int> as predicate
8:     priority_queue <int, vector<int>, greater<int>> numsInPrioQ;
9:     cout << "Inserting {10, 5, -1, 20} into the priority queue" << endl;
10:    numsInPrioQ.push(10);
11:    numsInPrioQ.push(5);
12:    numsInPrioQ.push(-1);
13:    numsInPrioQ.push(20);
14:
15:    cout << "Deleting " << numsInPrioQ.size() << " elements" << endl;
16:    while(!numsInPrioQ.empty())
17:    {
18:        cout << "Deleting topmost element " << numsInPrioQ.top() << endl;
19:        numsInPrioQ.pop();
20:    }
21:
22:    return 0;
23: }
24: 
```

### 输出

正在将 {10, 5, -1, 20} 插入优先队列
正在删除 4 个元素
正在删除顶部元素 -1
正在删除顶部元素 5
正在删除顶部元素 10
正在删除顶部元素 20

### 分析

本示例中的大部分代码以及提供给优先队列的所有值均与清单 24.6 中的有意保持一致。然而，输出显示两个队列的行为不同。优先队列中的这些元素使用第 8 行中的谓词 `greater<int>` 进行比较。由于此谓词，数值最小的整数被评估为大于其他元素，因此被放置在顶部位置。因此，第 19 行使用的函数 `top()` 用于显示优先队列中的最小整数，随后由第 20 行的 `pop()` 操作将其删除。因此，在弹出元素时，此优先队列按递增数值顺序弹出整数。

### 总结

本课讲解了三种关键自适应容器——STL `stack`、`queue` 和 `priority_queue` 容器的用法。这些类为其内部存储要求调整了顺序容器，但通过其成员函数，它们呈现出使堆栈和队列如此独特的行为特征。

### 问答

问：可以修改堆栈中间的元素吗？

答：不可以，因为修改将与堆栈的目的相矛盾，堆栈应该是后进先出（LIFO）容器。

问：我可以遍历队列中的所有元素吗？

答：队列不提供迭代器，队列中的元素只能通过成员方法 `front()` 和 `back()` 在两端访问。

问：STL 算法可以与自适应容器一起使用吗？

答：STL 算法使用迭代器。因为 `stack` 类和 `queue` 类都不提供标记范围末尾的迭代器，因此无法在这些容器上使用 STL 算法。

### 研习

研习部分提供测验问题，帮助您巩固对所学内容的理解，并提供练习，让您有机会运用所学知识。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

### 测验

- 1. 您可以更改 `priority_queue` 类对某个元素的行为吗，使得值最大的元素最后被弹出？
- 2. 您有一个类 `Coin` 的优先队列。您需要为 `priority_queue` 类定义哪个成员运算符，以便将值更大的硬币显示在顶部位置？
- 3. 您有一个类 `Coin` 的堆栈，并向其中压入了六个对象。您可以访问或删除第一个插入的硬币吗？

### 练习

- 1. 一群人（类 `Person` 中）正在邮局排队。`Person` 包含保存年龄和性别的成员属性，定义如下

```cpp
class Person
{
    public:
        int age;
        bool isFemale;
};
```

修改此类，使得包含其对象的优先队列能按照老年人和女性（按此顺序）提供优先服务。

- 2. 编写一个程序，使用 `stack` 类反转用户的字符串输入。

## 第 25 课。使用 STL 处理位标志

使用位是存储设置和标志的高效方式。标准模板库（STL）提供了帮助组织和操作位信息的类。本课将向您介绍

- bitset 类
- vector<bool> 类

### bitset 类

std::bitset 是专为处理位和位标志信息而设计的 STL 类。std::bitset 不是 STL 容器类，因为它无法调整自身大小。它是一个实用工具类，针对处理在编译时已知长度的位序列进行了优化。

> **提示**
>
> 要使用类 `std::bitset`，请包含头文件 `<bitset>`：
>
> `#include <bitset>`

### 实例化 std::bitset

bitset 模板类要求您提供一个模板参数，其中包含类实例需要管理的位数：

```
bitset<4> fourBits; // 4 bits initialized to 0000
```

您还可以用表示位序列的 char* 字符串字面量来初始化 bitset：

```
bitset<5> fiveBits("10101"); // 5 bits 10101
```

在实例化另一个 bitset 的同时从一个 bitset 复制非常简单：

```
bitset<5> fiveBitsCopy(fiveBits);
```

清单 25.1 演示了 bitset 类的一些实例化技术。

### 输入

### 清单 25.1 实例化 std::bitset

```cpp
0: #include <bitset>
1: #include <iostream>
2: #include <string>
3:
4: int main()
5: {
6:     using namespace std;
7:
8:     bitset<4> fourBits; // 4 bits initialized to 0000
9:     cout << "Initial contents of fourBits: " << fourBits << endl;
10:
11:    bitset<5> fiveBits("10101"); // 5 bits 10101
12:    cout << "Initial contents of fiveBits: " << fiveBits << endl;
13:
14:    bitset<6> sixBits(0b100001); // binary literal introduced in C++14
15:    cout << "Initial contents of sixBits: " << sixBits << endl;
16:
17:    bitset<8> eightBits(255); // 8 bits initialized to long int 255
18:    cout << "Initial contents of eightBits: " << eightBits << endl;
19:
20:    // instantiate one bitset as a copy of another
21:    bitset<8> eightBitsCopy(eightBits);
22:
23:    return 0;
24: }
```

### 输出

fourBits 的初始内容: 0000
fiveBits 的初始内容: 10101
sixBits 的初始内容: 100001
eightBits 的初始内容: 11111111

### 分析

本示例演示了构造 bitset 对象的四种不同方式。默认构造函数在第 8 行将位序列初始化为 0。第 11 行使用包含所需位序列表示形式的字符串。第 14 行和第 17 行演示了使用二进制字面量和整数来初始化 bitset，而第 21 行演示了使用复制构造函数从另一个 bitset 对象进行初始化。请注意，在这些示例中，您都必须以模板参数的形式提供 bitset 应包含的位数。此数字在编译时固定，不是动态的。您不能向 bitset 插入比代码中指定的更多位；这与 vector 不同，vector 中您可以插入比编译时计划的大小更多的元素。

