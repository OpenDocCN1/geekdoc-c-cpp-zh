

你按位置顺序向 vector 中添加元素，先在位置 0，然后是位置 1，接着是位置 2，依此类推。成员函数 push_back 在下一个可用位置添加一个元素。例如，下面的代码为 vector sample 的元素 0、1 和 2 赋予初始值：

```
vector<double> sample;
sample.push_back(0.0);
sample.push_back(1.1);
sample.push_back(2.2);
```

在 C++11 中，我们可以像初始化数组一样初始化 vector：

```
vector <double> sample = {0.0, 1.1, 2.2};
```

vector 中元素的数量称为 vector 的大小。可以使用成员函数 size 来确定 vector 中有多少个元素。例如，在执行完前面所示的代码后，sample.size() 返回 3。你可以按如下方式输出 vector sample 中当前的所有元素：

```
for (int i = 0; i < sample.size(); i++)
    cout << sample[i] << endl;
```

函数 size 返回 unsigned int 类型的值，而不是 int 类型的值。（unsigned int 类型只允许非负整数值。）当需要该值为 int 类型时，这个返回值应当自动转换为 int 类型，但某些编译器可能会警告你，在需要 int 的地方使用了 unsigned int。如果你想非常稳妥，可以始终使用类型转换将返回的 unsigned int 转换为 int，或者像这个 for 循环这样的情况，使用 unsigned int 类型的循环控制变量，如下所示：

```
for (unsigned int i = 0; i < sample.size(); i++)
    cout << sample[i] << endl;
```

等价地，我们可以使用基于范围的 for 循环：

```
for (auto i : sample)
    cout << i << endl;
```

显示 8.9 中给出了一个简单的演示，说明了一些基本的 vector 技术。

有一个 vector 构造函数，它接受一个整数参数，并将参数给出的位置数量进行初始化。例如，如果你按如下方式声明 v：

```
vector<int> v(10);
```

那么前十个元素将被初始化为 0，v.size() 将返回 10。然后你可以使用 v[i] 为 i 等于 0 到 9 的值设置第 i 个元素的值。特别是，下面的代码可以紧跟在声明之后：

```
for (unsigned int i = 0; i < 10; i++)
    v[i] = i;
```

## 显示 8.9 使用 Vector

```
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> v;
    cout << "Enter a list of positive numbers.\n"
         << "Place a negative number at the end.\n";
    int next;
    cin >> next;
    while (next > 0)
    {
        v.push_back(next);
        cout << next << " added. ";
        cout << "v.size() = " << v.size() << endl;
    }
    cout << "You entered:\n";
    for (unsigned int i = 0; i < v.size(); i++)
        cout << v[i] << " ";
    cout << endl;
    return 0;
}
```

### 示例对话

请输入一系列正数。
在末尾放置一个负数。
2 4 6 8 -1
2 已添加。v.size() = 1
4 已添加。v.size() = 2
6 已添加。v.size() = 3
8 已添加。v.size() = 4
你输入了：
2 4 6 8

要设置第 i 个元素，当 i 大于或等于 10 时，你将使用 push_back。

当你使用带有整数参数的构造函数时，数值 vector 将被初始化为数值类型的零。如果 vector 的基类型是类类型，则使用默认构造函数进行初始化。

vector 的定义在库 vector 中，它将 vector 放在 std 命名空间中。因此，使用 vector 的文件将包含以下内容（或类似内容）：

```
#include <vector>
using namespace std;
```

## 陷阱 超出 vector 大小使用方括号

如果 v 是一个 vector 且 i 大于或等于 v.size()，那么元素 v[i] 尚不存在，需要使用 push_back 添加元素直到包括位置 i。如果你尝试为 i 大于或等于 v.size() 的 v[i] 赋值，如下所示：

```
v[i] = n;
```

那么你可能会或可能不会收到错误消息，但你的程序无疑会在某个时点表现异常。

## Vectors

vector 的使用方式与数组非常相似，但 vector 没有固定大小。如果它需要更多容量来存储另一个元素，其容量会自动增加。vector 在库 <vector> 中定义，它将 vector 放在 std 命名空间中。因此，使用 vector 的文件将包含以下内容（或类似内容）：

```
#include <vector>
using namespace std;
```

给定 Base_Type 的 vector 类写作 vector <Base_Type>。两个示例 vector 声明如下：

```
vector<int> v; //default constructor
//producing an empty vector.
vector<AClass> record(20); //vector constructor
//for AClass to initialize 20
elements.
```

元素通过成员函数 push_back 添加到 vector 中，如下所示：

```
v.push_back(42);
```

一旦某个元素位置通过 push_back 或构造函数初始化接收到其第一个元素，该元素位置随后就可以使用方括号表示法进行访问，就像访问数组元素一样。

## 编程提示 vector 赋值行为良好

vector 的赋值运算符会对赋值运算符左侧的 vector 进行逐元素赋值（在需要时增加容量，并重置赋值运算符左侧 vector 的大小）。因此，只要基类型的赋值运算符对基类型的元素进行独立副本，那么 vector 的赋值运算符就会生成独立副本。请注意，要使赋值运算符生成赋值运算符右侧 vector 的完全独立副本，要求基类型的赋值运算符生成完全独立的副本。vector 的赋值运算符好坏取决于其基类型的赋值运算符。（关于为需要它的类重载赋值运算符的详细信息，见第 11 章。）

## 效率问题

在任意时刻，vector 都有一个容量，即当前已为其分配内存的元素数量。可以使用成员函数 capacity() 来查找 vector 的容量。不要将 vector 的容量与 vector 的大小混淆。大小是 vector 中的元素数量，而容量是已分配内存的元素数量。通常，容量大于大小，且容量始终大于或等于大小。

每当 vector 耗尽容量并需要为额外成员腾出空间时，容量会自动增加。增加的确切数量取决于实现，但始终允许比立即需要的更多容量。一种常用的实现方案是，每当需要增加时容量翻倍。由于增加容量是一项复杂任务，这种以大块重新分配容量的方法比分配大量小块更高效。

> **大小和容量** vector 的大小是 vector 中的元素数量。vector 的容量是当前已为其分配内存的元素数量。对于 vector v，可以使用成员函数 v.size() 和 v.capacity() 来获取大小和容量。

你可以完全忽略 vector 的容量，这不会对程序的行为产生任何影响。但是，如果效率是一个问题，你可能希望自己管理容量，而不仅仅是接受每当需要更多容量时就将容量翻倍的默认行为。你可以使用成员函数 reserve 显式增加 vector 的容量。例如，

```
v.reserve(32);
```

将容量设置为至少 32 个元素，以及

```
v.reserve(v.size() + 10);
```

将容量设置为比 vector 中当前容量多至少 10 个元素。请注意，你可以依赖 v.reserve 来增加 vector 的容量，但如果参数小于当前容量，它不一定会减小 vector 的容量。

你可以使用成员函数 resize 更改 vector 的大小。例如，下面的代码将 vector 的大小调整为 24 个元素：

```
v.resize(24);
```

如果之前的大小小于 24，那么新元素将按照我们为带整数参数的构造函数描述的方式进行初始化。如果之前的大小大于 24，那么除了前 24 个元素外，所有元素都将丢失。如果需要，容量会自动增加。使用 resize 和 reserve，当不再需要某些元素或某些容量时，可以缩小 vector 的大小和容量。

## 自测练习

- 19. 下面的程序合法吗？如果合法，输出是什么？

```
#include <iostream>
#include <vector>
using namespace std;

int main( )
{
    vector<int> v(10);
    int i;
    for (i = 0; i < v.size( ); i++)
        v[i] = i;

    vector<int> copy;
    copy = v;
    v[0] = 42;
    for (i = 0; i < copy.size( ); i++)
        cout << copy[i] << " ";
    cout << endl;
    return 0;
}
```

- 20. vector 的大小和容量有什么区别？

