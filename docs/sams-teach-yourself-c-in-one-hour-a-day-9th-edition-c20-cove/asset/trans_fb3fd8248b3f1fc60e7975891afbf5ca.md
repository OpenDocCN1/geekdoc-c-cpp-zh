

> **提示**
>
> 注意第 14 行中二进制字面量 `0b0100001` 的用法。前缀 `0b` 或 `0B` 告诉编译器，接下来的数字是整数的二进制表示。

## 使用 std::bitset 及其成员

`bitset` 类提供了成员函数，用于向 bitset 插入数据、设置或重置内容、读取位，或将位写入流。它还提供了运算符，用于显示 bitset 的内容并执行按位逻辑运算等操作。

### std::bitset 中的有用运算符

你在第 12 课“运算符类型和运算符重载”中了解了运算符，同时也了解到运算符最重要的作用是提高类的可用性。`std::bitset` 提供了运算符，使使用这个类变得非常容易。这些运算符在表 25.1 中列出，并使用清单 25.1 中的示例 bitset `fourBits` 进行说明。

表 25.1 std::bitset 支持的运算符

| 运算符 | 描述 | 示例 |
| :--- | :--- | :--- |
| `<<` | 将位序列的文本表示插入输出流 | `cout << fourBits;` |
| `>>` | 将字符串插入 bitset 对象 | `"0101" >> fourBits;` |
| `&` | 执行按位 AND 操作 | `bitset<4> result(fourBits1 & fourBits2);` |
| `|` | 执行按位 OR 操作 | `bitset<4> result(fourBits1 | fourBits2);` |
| `^` | 执行按位 XOR 操作 | `bitset<4> result(fourBits1 ^ fourBits2);` |
| `~` | 执行按位 NOT 操作 | `bitset<4> result(~fourBits1);` |
| `>>=` | 执行按位右移 | `fourBits >>= (2); // Shift two bits to the right` |
| `<<=` | 执行按位左移 | `fourBits <<= (2); // Shift bits two positions left` |
| `[N]` | 返回序列中第 N 位的引用 | `fourBits[2] = 0; // sets the third bit to 0 bool flag = fourBits[2]; // reads the third bit` |

此外，`std::bitset` 还提供了 `|=`、`&=`、`^=` 和 `-=` 等运算符，用于对 `bitset` 对象执行按位操作。

## std::bitset 成员方法

位可以保存两种状态：置位（1）或复位（0）。为了帮助操作 bitset 的内容，你可以使用表 25.2 中列出的成员函数，这些函数可以帮助你处理单个位或 bitset 中的所有位。

表 25.2 std::bitset 中常用的成员方法

| 函数 | 描述 | 示例 |
| :--- | :--- | :--- |
| set() | 将序列中所有位设置为 1 | `fourBits.set(); // sequence now contains: '1111'` |
| set(N, val=1) | 将第 n 位设置为 val 指定的值（默认值为 1） | `fourBits.set(2, 0); // sets third bit to 0` |
| reset() | 将序列中所有位重置为 0 | `fourBits.reset(); // sequence contains: '0000'` |
| reset(N) | 清除第 n 位 | `fourBits.reset(2); // the third bit is now 0` |
| flip() | 切换序列中所有位 | `fourBits.flip(); // 0101 changes to 1010` |
| size() | 返回序列中的位数 | `size_t numBits = fourBits.size(); // returns 4` |
| count() | 返回为 true 的位数 | `size_t numBitsSet = fourBits.count(); size_t numBitsReset = fourBits.size() - fourBits.count();` |
| to_ulong() | 返回与 `bitset` 内容对应的 `unsigned long` 值 | `unsigned long value = fourBits.to_ulong();` |
| to_ullong() | 返回与 `bitset` 内容对应的 `unsigned long long` 值 | `unsigned long long value = fourBits.to_ullong();` |
| all() | 如果所有位都设置为 `true`，则返回 `true`；否则返回 `false` | `if(fourBits.all()) { /* do something */ }` |
| any() | 如果任何一位设置为 `true`，则返回 `true`；否则返回 `false` | `if(fourBits.any()) { /* do something */ }` |
| none() | 如果没有位设置为 `true`，则返回 `true`；否则返回 `false` | `if(fourBits.none()) { /* do something */ }` |

清单 25.2 演示了这些成员方法和运算符的用法。

### 输入

### 清单 25.2 使用 bitset 执行逻辑操作

```
0: #include <bitset>
1: #include <string>
2: #include <iostream>
3:
4: int main()
5: {
6:     using namespace std;
7:     bitset<8> inputBits;
8:     cout << "Enter a 8-bit sequence: ";
9:
10:    cin >> inputBits; // store user input in bitset
11:
12:    cout << "Num is you supplied: " << inputBits.count() << endl;
13:    cout << "Num 0s you supplied: ";
14:    cout << inputBits.size() - inputBits.count() << endl;
15:
16:    bitset<8> inputFlipped(inputBits); // copy
17:    inputFlipped.flip(); // toggle the bits
18:
19:    cout << "Flipped version is: " << inputFlipped << endl;
20:
21:    cout << "Result of AND, OR and XOR between the two:" << endl;
22:    cout << inputBits << " & " << inputFlipped << " = ";
23:    cout << (inputBits & inputFlipped) << endl; // bitwise AND
24:
25:    cout << inputBits << " | " << inputFlipped << " = ";
26:    cout << (inputBits | inputFlipped) << endl; // bitwise OR
27:    cout << inputBits << " ^ " << inputFlipped << " = ";
28:    cout << (inputBits ^ inputFlipped) << endl; // bitwise XOR
29:
30:    cout << (inputBits ^ inputFlipped) << endl; // bitwise XOR
31:
32: }
```

### 输出

```
Enter a 8-bit sequence: 10110101
Num is you supplied: 5
Num 0s you supplied: 3
Flipped version is: 01001010
Result of AND, OR and XOR between the two:
10110101 & 01001010 = 00000000
10110101 | 01001010 = 11111111
10110101 ^ 01001010 = 11111111
```

### 分析

这个交互式程序演示了使用 std::bitset 在两个位序列之间执行按位操作是多么容易，同时也展示了其流运算符的实用性。std::bitset 实现的移位运算符（>> 和 <<）使得将位序列写入屏幕以及以字符串格式从用户读取位序列变得简单。inputBits 包含用户提供的序列，在第 10 行中被输入其中。在第 12 行中使用的 count() 告诉序列中 1 的数量，而 0 的数量则被计算为 size()（返回 bitset 中的位数）与 count() 之间的差值，如第 14 行所示。inputFlipped 最初是 inputBits 的副本，然后使用 flip() 进行翻转，如第 17 行所示。随后它包含逐位翻转的序列——即切换（0 变为 1，反之亦然）。程序的其余部分演示了两个 bitset 之间按位 AND、OR 和 XOR 操作的结果。

### 注意

bitset<> 不能动态调整自身大小。只有在编译时已知序列中要存储的位数时，才可以使用 bitset。

STL 为程序员提供了 vector<bool> 类（在某些 STL 实现中也称为位向量），用于克服这一缺陷。

## vector<bool> 类

vector<bool> 类是 std::vector 的偏特化，旨在存储布尔数据。该类能够动态调整自身大小。因此，程序员不需要知道在编译时要存储的布尔标志的数量。

### 提示

```
To use the class `std::vector<bool>`, include the header `<vector>`:

#include <vector>
```

### 实例化 vector<bool>

实例化 vector<bool> 与实例化 vector 类似，带有一些方便的重载：

```
vector<bool> boolFlags1;
```

例如，你可以创建一个包含 10 个布尔值的向量作为起始，每个都初始化为 1（即 true）：

```
vector<bool> boolFlags2(10, true);
```

你也可以创建一个作为另一个副本的对象：

```
vector<bool> boolFlags2Copy(boolFlags2);
```

清单 25.3 演示了 `vector<bool>` 的一些实例化技术。

### 输入

### 清单 25.3 实例化 vector<bool>

```
0: #include <vector>
1:
2: int main()
3: {
4:     using namespace std;
5:
6:     // Instantiate an object using the default constructor
7:     vector<bool> boolFlags1;
8:
9:     // Initialize a vector with 10 elements with value true
10:    vector<bool> boolFlags2(10, true);
11:
12:    // Instantiate one object as a copy of another
13:    vector<bool> boolFlags2Copy(boolFlags2);
14:
15:    return 0;
16: }
```

### 输出

这段代码片段不产生任何输出。

### 分析

本示例介绍了构造 `vector<bool>` 对象的一些方式。第 7 行使用默认构造函数。第 10 行演示了创建一个初始化为包含 10 个布尔标志的对象，每个标志都保存值 `true`。第 13 行演示了如何将一个 `vector<bool>` 构造为另一个的副本。

## vector<bool> 函数和运算符

`vector<bool>` 类提供了函数 `flip()`，用于切换序列中布尔值的状态；其功能与 `bitset<>::flip()` 类似。

除此之外，`vector<bool>` 类与 `std::vector` 非常相似，例如，你甚至可以将标志推入序列中。清单 25.4 更详细地演示了 `vector<bool>` 类的用法。

### 输入

### 清单 25.4 使用 `vector<bool>` 类

