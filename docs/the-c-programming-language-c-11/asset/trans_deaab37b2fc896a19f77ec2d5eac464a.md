

switch (answer) {
case 'y':
    return true;
case 'n':
    return false;
default:
    cout << "I'll take that for a no.\n";
    return false;
}

*switch*-语句将一个值与一组常量进行测试。case 常量必须互不相同，如果被测试的值与它们中的任何一个都不匹配，则选择 **default**。如果没有提供 **default**，则当值与任何 case 常量都不匹配时不采取任何操作。

几乎所有程序都会使用循环。例如，我们可能希望给用户几次机会来生成可接受的输入：

```cpp
bool accept3()
{
    int tries = 1;
    while (tries < 4) {
        cout << "Do you want to proceed (y or n)?\n";        // write question
        char answer = 0;
        cin >> answer;        // read answer
        switch (answer) {
        case 'y':
            return true;
        case 'n':
            return false;
        default:
            cout << "Sorry, I don't understand that.\n";
            ++tries;        // increment
        }
        cout << "I'll take that for a no.\n";
        return false;
    }
}
```

*while*-语句会一直执行，直到其条件变为 **false**。

### 2.2.5 指针、数组和循环

可以像这样声明类型为 **char** 的元素数组：

```cpp
char v[6];    // array of 6 characters
```

同样，可以像这样声明指针：

```cpp
char* p;    // pointer to character
```

在声明中，[] 表示“数组”，* 表示“指向”。所有数组的下界均为 **0**，因此 v 有六个元素，即 v[0] 到 v[5]。数组的大小必须是常量表达式（§2.2.3）。指针变量可以保存适当类型对象的地址：

```cpp
char* p = &v[3];      // p points to v's fourth element
char x = *p;          // "p is the object that p points to"
```

在表达式中，前置一元 * 表示“内容”，前置一元 & 表示“地址”。我们可以用图形表示该初始化定义的结果：

![](img/998771956065977f4779cce408a47b13_59_0.png)

考虑将十个元素从一个数组复制到另一个数组：

```cpp
void copy_fct()
{
    int v1[10] = {0,1,2,3,4,5,6,7,8,9};
    int v2[10];       // to become a copy of v1
    for (auto i = 0; i != 10; ++i)   // copy elements
        v2[i] = v1[i];
    // ...
}
```

这条 for 语句可以读作“将 i 设为零；当 i 不等于 10 时，复制第 i 个元素并递增 i。”当应用于整数变量时，递增运算符 ++ 只需加 1。C++ 还提供了一种更简单的 for 语句，称为范围 for 语句，用于以最简单的方式遍历序列：

```cpp
void print()
{
    int v[] = {0,1,2,3,4,5,6,7,8,9};
    for (auto x : v)      // for each x in v
        cout << x << '\n';
    for (auto x : {10,21,32,43,54,65})
        cout << x << '\n';
    // ...
}
```

第一条范围 for 语句可以读作“对 v 中的每个元素，从第一个到最后一个，将其副本放入 x 并打印它。”请注意，使用列表初始化时不必指定数组边界。范围 for 语句可用于任何元素序列（§3.4.1）。

如果我们不希望将 v 中的值复制到变量 x，而只是让 x 引用一个元素，可以这样写：

```cpp
void increment()
{
    int v[] = {0,1,2,3,4,5,6,7,8,9};

    for (auto& x : v)
        ++x;

    // ...
}
```

在声明中，一元后缀 `&` 表示“引用”。引用与指针类似，只不过你不需要使用前置 `*` 来访问引用所指向的值。此外，引用在初始化后不能再被改为引用其他对象。在声明中使用时，运算符（如 `&`、`*` 和 `[]`）称为 *声明符运算符*：

```cpp
T a[n];        // T[n]: array of n Ts (§7.3)
T* p;           // T*: pointer to T (§7.2)
T& r;          // T&: reference to T  (§7.7)
T f(A);        // T(A): function taking an argument of type A returning a result of type T (§2.2.1)
```

我们力求确保指针始终指向一个对象，以便对其解引用是有效的。当没有可指向的对象，或者需要表示“没有可用对象”的概念时（例如，列表的末尾），我们将指针的值设为 `nullptr`（“空指针”）。所有指针类型共享唯一的 `nullptr`：

```cpp
double* pd = nullptr;
Link<Record>* lst = nullptr;     // pointer to a Link to a Record
int x = nullptr;                 // error: nullptr is a pointer not an integer
```

## 2.3 用户定义类型

我们将由基本类型（§2.2.2）、**const** 修饰符（§2.2.3）和声明符运算符（§2.2.5）构建的类型称为 *内置类型*。C++ 的内置类型和操作集合丰富，但刻意保持低级。它们直接且高效地反映了传统计算机硬件的能力。然而，它们并未为程序员提供便捷编写高级应用程序的高级设施。相反，C++ 为内置类型和操作增加了一套精巧的 *抽象机制*，程序员可以利用这些机制构建此类高级设施。C++ 的抽象机制主要旨在让程序员设计和实现自己的类型（配备合适的表示和操作），并能简单优雅地使用这些类型。使用 C++ 的抽象机制在内置类型基础上构建的类型称为 *用户定义类型*。它们被称为类和枚举。本书大部分内容致力于用户定义类型的设计、实现和使用。本章剩余部分介绍了为此目的提供的最简单、最基本的设施。第 3 章对抽象机制及其支持的编程风格进行了更完整的描述。第 4 章和第 5 章概述了标准库，由于标准库主要由用户定义类型组成，它们提供了使用第 2 章和第 3 章中介绍的语言设施和编程技术可以构建的示例。

### 2.3.1 结构体

构建新类型的第一步通常是将其所需的元素组织成一种数据结构，即 *结构体*：

```cpp
struct Vector {
  int sz; // number of elements
  double* elem; // pointer to elements
};
```

**Vector** 的第一个版本由一个 **int** 和一个 **double*** 组成。

可以像这样定义类型为 **Vector** 的变量：

```cpp
Vector v;
```

然而，单靠它本身没什么用，因为 **v 的** **elem** 指针没有指向任何对象。为了有用，我们必须给 *v* 提供一些可指向的元素。例如，可以这样构造一个 **Vector**：

```cpp
void vector_init(Vector& v, int s)
{
  v.elem = new double[s]; // allocate an array of s doubles
  v.sz = s;
}
```

也就是说，**v 的** **elem** 成员获得由 **new** 运算符生成的指针，**v 的** **size** 成员获得元素数量。**Vector&** 中的 **&** 表示我们以 *非常量* 引用方式传递 **v**（§2.2.5，§7.7）；这样，**vector_init()** 就可以修改传递给它的向量。

**new** 运算符从称为 *自由存储区* 的区域分配内存（也称为 *动态内存* 和 *堆*；§11.2）。

**vector** 的简单用法如下：

```cpp
double read_and_sum(int s)
    // read s integers from cin and return their sum; s is assumed to be positive
{
    Vector v;
    vector_init(v, s);                // allocate s elements for v
    for (int i = 0; i < s; ++i)
        cin >> v.elem[i];               // read into elements

    double sum = 0;
    for (int i = 0; i < s; ++i)
        sum += v.elem[i];               // take the sum of the elements
    return sum;
}
```

在我们的 **vector** 变得像标准库 **vector** 一样优雅和灵活之前，还有很长的路要走。特别是，**vector** 的用户必须了解 **vector** 表示的每一个细节。本章和下一章将逐步改进 **vector**，将其作为语言特性和技术的示例。第 4 章介绍了标准库 **vector**，其中包含许多很好的改进，第 31 章在其他标准库设施的背景下介绍了完整的 **vector**。

- 我使用 **vector** 和其他标准库组件作为示例
- 以说明语言特性和设计技术，以及
- 帮助你学习和使用标准库组件。

不要重新发明标准库组件，例如 **vector** 和 **string**；请直接使用它们。

我们使用 `.`（点）通过名称（或引用）访问 **结构体** 成员，并使用 `->` 通过指针访问 **结构体** 成员。例如：

```cpp
void f(Vector v, Vector& rv, Vector* pv)
{
    int i1 = v.sz;           // access through name
    int i2 = rv.sz;          // access through reference
    int i3 = pv->sz;         // access through pointer
}
```

### 2.3.2 类

将数据与其上的操作分开指定具有优势，例如可以以任意方式使用数据。然而，为了让用户定义类型具备“实际类型”应有的所有属性，表示与操作之间需要更紧密的连接。特别是，我们通常希望将表示对用户不可见，以便简化使用、保证数据的一致性使用，并允许我们日后改进表示。为此，我们必须区分类型的接口（由所有人使用）及其实现（可访问那些否则不可访问的数据）。用于此目的的语言机制称为 **类**。类被定义为具有一组 **成员**，这些成员可以是数据、函数或类型成员。接口由类的 **公共** 成员定义，**私有** 成员仅通过该接口可访问。例如：

