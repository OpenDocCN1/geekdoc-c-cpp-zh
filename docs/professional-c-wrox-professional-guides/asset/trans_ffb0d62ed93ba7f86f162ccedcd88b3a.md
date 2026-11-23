
同样，有 rbegin() 和 rend() 方法用于处理反向迭代器。

> 半开区间概念也适用于传递给容器方法（如 insert() 和 erase()）的迭代器范围。有关详细信息，请参见本章后面的特定容器描述。

## C++11 更改

C++11 对 STL 容器引入了几项更改。其中一项更改是引入无序关联容器（也称为哈希表），本章后面将对其进行讨论。

其他更改与性能相关。所有 STL 容器现在都通过包含移动构造函数和移动赋值运算符来实现移动语义。这些使用右值引用，如第 9 章所述。这一好处是我们可以轻松地按值从函数返回 STL 容器，而不会导致性能下降。请看以下函数：

```cpp
vector<int> createVectorOfSize(size_t size)
{
    vector<int> vec(size);
    int contents = 0;
    for (auto& i : vec)
        i = contents++;
    return vec;
}
```

代码片段来自 CreateVectorOfSize/CreateVectorOfSize.cpp

如果没有移动语义，前面的函数将创建一个名为 vec 的局部向量。然后 return 语句会对 vec 进行副本并从函数返回它。借助 STL 容器中的 C++11 移动语义支持，避免了对向量的这种复制。相反，return 语句将移动向量。在此情况下可以移动，因为 vec 将超出作用域。

同样，push 操作也可以利用移动语义在某些情况下提高性能。例如，假设你有一个类型为 Element 的元素向量，如下所示：

```cpp
class Element
{
    public:
    Element(int i, string str) : mI(i), mStr(str) {}
    protected:
    int mI;
    string mStr;
};
```

```cpp
int main()
{
    vector<Element> vec;
    return 0;
}
```
代码片段来自 MovePushBack\MovePushBack.cpp

向此向量添加元素可以按以下方式进行：

```cpp
Element myElement(12, "Twelve");
vec.push_back(myElement);
```
代码片段来自 MovePushBack\MovePushBack.cpp

但是，由于 myElement 不是临时对象，push_back() 调用会对 myElement 进行副本并将其放入向量中。如果按以下方式调用 push_back() 方法，可以避免这种复制：

```cpp
vec.push_back(Element(12, "Twelve"));
```
代码片段来自 MovePushBack\MovePushBack.cpp

vector 类定义了 push_back(T&& val)，它是 push_back(const T& val) 的移动等效版本。前面对 vec.push_back() 的调用将触发移动版本的调用，因为对 Element 构造函数的调用会产生一个临时对象。push_back() 方法将把这个临时 Element 对象移入向量中，避免任何复制。

使用 C++11 统一初始化（第 9 章），前面的内容也可以写成如下形式：

```cpp
vec.push_back({12, "Twelve"});
```
代码片段来自 MovePushBack\MovePushBack.cpp

此外，C++11 为大多数 STL 容器添加了原地构造操作的支持。Emplace 意为“原地构造”。一个示例是向量对象上的 emplace_back()，它不复制或移动任何内容。相反，它在容器中腾出空间并原地构造对象。以下是一个示例。

```cpp
vec.emplace_back(12, "Twelve");
```

emplace 方法将可变数量的参数作为可变参数模板。可变参数模板在第 20 章中讨论。使用移动语义时，emplace_back() 和 push_back() 之间的性能差异取决于特定编译器如何实现这些操作。在大多数情况下，你可以根据偏好的语法来选择其中之一。

```cpp
vec.push_back(12, "Twelve");
// Or
vec.emplace_back(12, "Twelve");
```

## 顺序容器

vector、deque、list、array 和 forward_list 称为顺序容器。了解顺序容器的最佳方法是通过 vector 的示例入门，vector 是最常用的容器。下一节将详细介绍 vector 作为顺序容器的示例，随后是对 deque、list、array 和 forward_list 的较简要描述。一旦你熟悉顺序容器，在它们之间切换就非常简单了。

### vector

STL vector 类似于标准 C 风格数组：元素存储在连续内存中，每个元素占据自己的“槽位”。你可以对向量进行索引，也可以在末尾添加新元素，并将其插入到任何其他位置。向量中插入和删除元素通常需要线性时间，尽管这些操作在向量末尾实际上以摊销常数时间运行，本章后面“向量内存分配方案”部分将对此进行解释。单个元素的随机访问具有常数复杂度。

#### vector 概述

vector 在 <vector> 头文件中定义为带有两个类型参数的类模板：要存储的元素类型和分配器类型。

```cpp
template <class T, class Allocator = allocator<T> > class vector;
```

Allocator 参数指定客户端可以设置的内存分配器对象的类型，以便使用自定义内存分配。此模板参数有一个默认值。

> Allocator 类型参数的默认值对大多数应用程序来说已足够。程序员通常不觉得自定义分配器有用，但第 17 章提供了更多详细信息，以防你感兴趣。本章假设你始终使用默认分配器。

#### 固定长度向量

使用 vector 的最简单方法是将其作为固定长度数组。vector 提供一个允许你指定元素数量的构造函数，并提供重载的 operator[] 以访问和修改这些元素。C++ 标准规定，当使用 operator[] 访问向量边界外的元素时，结果是未定义的。这意味着任何编译器都可以决定在这种情况下的行为。例如，当程序以调试模式编译时，Microsoft Visual C++ 会给出运行时错误消息。在发布模式中，出于性能原因，这些检查被禁用。请注意，标准确实提供了一个 at() 方法，它会执行边界检查，本章后面将对此进行讨论。

> 与“真实”数组索引类似，vector 上的 operator[] 不提供边界检查。

例如，这是一个用于“归一化”测试分数的小程序，以便将最高分设置为 100，并相应调整所有其他分数。该程序创建一个包含 10 个 double 的向量，将所有元素初始化为 0.0，从用户处读取 10 个值，将每个值除以最高分（乘以 100），并打印出新值。为简洁起见，该程序省略了错误检查。

```cpp
vector<double> doubleVector(10); // Create a vector of 10 doubles.
// Initialize max to smallest number
double max = numeric_limits<double>::lowest();
for (size_t i = 0; i < 10; i++) {
    doubleVector[i] = 0.0;
}
for (size_t i = 0; i < 10; i++) {
    cout << "Enter score " << i + 1 << ": ";
    cin >> doubleVector[i];
    if (doubleVector[i] > max) {
        max = doubleVector[i];
    }
}
max /= 100.0;
for (size_t i = 0; i < 10; i++) {
    doubleVector[i] /= max;
    cout << doubleVector[i] << " ";
}
```

代码片段来自 TestScores\TestScores.cpp

如本示例所示，你可以像使用标准 C 风格数组一样使用 vector。

> 向量上的 operator[] 通常返回对元素的引用，该引用可用于赋值语句的左侧。如果在 const 向量对象上调用 operator[]，它将返回对 const 元素的引用，该引用不能用作赋值的目标。有关此技巧的实现详细信息，请参见第 18 章。

#### 指定初始元素值

创建向量时可以按如下方式为元素指定初始值：

```cpp
vector<double> doubleVector(10, 0.0); // 10 doubles of value 0.0
// Initialize max to smallest number
double max = numeric_limits<double>::lowest();
// No need to initialize each element: the constructor did it for you.
for (size_t i = 0; i < 10; ++i) {
    cout << "Enter double value #" << i + 1 << ": ";
    cin >> doubleVector[i];
    if (doubleVector[i] > max) {
        max = doubleVector[i];
    }
}
max /= 100.0;
for (size_t i = 0; i < 10; i++) {
    doubleVector[i] /= max;
    cout << doubleVector[i] << " ";
}
```

代码片段来自 TestScores\TestScores\InitialElem.cpp

#### 其他向量元素访问方法

除了使用 operator[] 之外，你还可以通过 at()、front() 和 back() 访问向量元素。at() 方法与 operator[] 相同，只是它会执行边界检查，如果索引超出范围，则抛出 out_of_range 异常。front() 和 back() 分别返回向量第一个和最后一个元素的引用。

> 所有向量元素访问都以常数复杂度运行。

#### 动态长度向量

vector 的真正威力在于其动态增长的能力。例如，考虑上一节中的测试分数归一化程序，并增加一个要求：它应该能够处理任意数量的测试分数。以下是新版本：

```cpp
vector<double> doubleVector; // Create a vector with zero elements.
// Initialize max to smallest number
double max = numeric_limits<double>::lowest();
for (size_t i = 0; true; i++) {
    double temp;
    cout << "Enter score #" << i + 1 << " (-1 to stop): ";
    cin >> temp;
    if (temp == -1) {
        break;
    }
    doubleVector.push_back(temp);
    if (temp > max) {
        max = temp;
    }
}
```
