

```cpp
// write question
char answer = 0;
cin >> answer;
// read answer
if (answer == 'y') return true;
return false;
}
```

为了与 << 输出运算符（"put to"）相匹配，>> 运算符（"get from"）用于输入；cin 是标准输入流。>> 的右操作数的类型决定了接受什么样的输入，而其右操作数是输入操作的目标。输出字符串末尾的 \n 字符表示换行（§2.2.1）。

通过考虑 n（表示 "no"）的回答，可以改进这个示例：bool accept2()

```cpp
bool accept2()
{
    cout << "Do you want to proceed (y or n)?\n";
    // write question
    char answer = 0;
    cin >> answer;
    // read answer
    switch (answer) {
    case 'y':
        return true;
    case 'n':
        return false;
    default:
        cout << "I'll take that for a no.\n";
        return false;
    }
}
```

switch 语句将一个值与一组常量进行测试。case 常量必须互不相同，如果所测试的值与其中任何一个都不匹配，则选择 default。如果没有提供 default，则当值与任何 case 常量都不匹配时不执行任何操作。

很少有程序不写循环。例如，我们可能希望给用户几次机会来产生可接受的输入：

```cpp
bool accept3()
{
    int tries = 1;
    while (tries < 4) {
        cout << "Do you want to proceed (y or n)?\n";
        // write question
        char answer = 0;
        cin >> answer;
        // read answer
        switch (answer) {
        case 'y':
            return true;
        case 'n':
            return false;
        default:
            cout << "Sorry, I don't understand that.\n";
            ++tries; // increment
        }
    }
    cout << "I'll take that for a no.\n";
    return false;
}
```

while 语句一直执行，直到其条件变为 false。

### 2.2.5 指针、数组和循环

char 类型元素的数组可以这样声明：

```cpp
char v[6]; // array of 6 characters
```

类似地，指针可以这样声明：

```cpp
char* p; // pointer to character
```

在声明中，[] 表示"……的数组"，* 表示"指向……的指针"。所有数组的下界都是 0，因此 v 有六个元素，v[0] 到 v[5]。数组的大小必须是常量表达式（§2.2.3）。指针变量可以保存适当类型对象的地址：char* p = &v[3]; // p 指向 v 的第四个元素

```cpp
char x = *p; // *p is the object that p points to
```

在表达式中，前缀一元 * 表示"……的内容"，前缀一元 & 表示"……的地址"。我们可以用图形表示该初始化定义的结果：

```text
p:
0:
1:
2:
3:
4:
5:
v:
```

考虑将十个元素从一个数组复制到另一个数组：

```cpp
void copy_fct()
{
    int v1[10] = {0,1,2,3,4,5,6,7,8,9};
    int v2[10]; // to become a copy of v1
    for (auto i = 0; i != 10; ++i) // copy elements
        v2[i] = v1[i];
    // ...
}
```

这个 for 语句可以读作"将 i 设为零；当 i 不等于 10 时，复制第 i 个元素并递增 i"。当应用于整数变量时，递增运算符 ++ 只是加 1。C++ 还提供了一种更简单的 for 语句，称为 range-for 语句，用于以最简单的方式遍历序列的循环：

```cpp
void print()
{
    int v[] = {0,1,2,3,4,5,6,7,8,9};
    for (auto x : v) // for each x in v
        cout << x << '\n';
    for (auto x : {10,21,32,43,54,65})
        cout << x << '\n';
    // ...
}
```

第一个 range-for 语句可以读作"对于 v 的每个元素，从第一个到最后一个，将其副本放入 x 并打印它"。注意，当我们用列表初始化数组时，不必指定数组边界。range-for 语句可用于任何元素序列（§3.4.1）。

如果我们不想把 v 中的值复制到变量 x，而只是让 x 引用一个元素，我们可以这样写：

```cpp
void increment()
{
    int v[] = {0,1,2,3,4,5,6,7,8,9};
    for (auto& x : v)
        ++x;
    // ...
}
```

在声明中，一元后缀 & 表示"对……的引用"。引用类似于指针，只是你不需要使用前缀 * 来访问引用所指的值。此外，引用在初始化之后不能改为引用另一个对象。在声明中使用时，运算符（如 &、* 和 []）称为声明符运算符：

```cpp
T a[n]; // T[n]: array of n Ts (§7.3)
T* p;   // T*: pointer to T (§7.2)
T& r;   // T&: reference to T (§7.7)
T f(A); // T(A): function taking an argument of type A returning a result of type T (§2.2.1)
```

我们努力确保指针始终指向一个对象，这样对它解引用才是有效的。当我们没有对象可指向，或者需要表示"没有可用对象"的概念时（例如，对于列表的末尾），我们给指针赋值为 nullptr（"空指针"）。所有指针类型共享同一个 nullptr：

```cpp
double* pd = nullptr;
Link<Record>* lst = nullptr; // pointer to a Link to a Record
int x = nullptr; // error: nullptr is a pointer not an integer
```

通常明智的做法是检查一个本应指向某物的指针参数是否确实指向了某物：

```cpp
int count_x(char* p, char x)
// count the number of occurrences of x in p[]
// p is assumed to point to a zero-terminated array of char (or to nothing)
{
    if (p == nullptr) return 0;
    int count = 0;
    for (; *p != 0; ++p)
        if (*p == x)
            ++count;
    return count;
}
```

注意，我们可以使用 ++ 将指针移动到指向数组的下一个元素，并且如果不需要，我们可以在 for 语句中省略初始化器。

count_x() 的定义假定 char* 是 C 风格的字符串，也就是说，该指针指向一个以零结尾的 char 数组。

在较旧的代码中，通常使用 0 或 NULL 而不是 nullptr（§7.2.2）。然而，使用 nullptr 消除了整数（如 0 或 NULL）与指针（如 nullptr）之间潜在的混淆。

## 第 2.3 节 用户定义类型

### 类型

我们把由基本类型（§2.2.2）、const 修饰符（§2.2.3）和声明符运算符（§2.2.5）构建的类型称为内置类型。C++ 的内置类型和操作集合很丰富，但刻意保持低级。它们直接而高效地反映了传统计算机硬件的能力。然而，它们并没有为程序员提供高级硬件来方便地编写高级应用程序。相反，C++ 用一套复杂的抽象机制来增强内置类型和操作，程序员可以用这些机制构建这样的高级设施。C++ 的抽象机制主要旨在让程序员设计和实现自己的类型，具有合适的表示和操作，并让程序员简单而优雅地使用这些类型。使用 C++ 的抽象机制由内置类型构建的类型称为用户定义类型。它们被称为类和枚举。本书的大部分内容致力于用户定义类型的设计、实现和使用。本章的其余部分介绍了为此提供的最简单、最基本的设施。第 3 章更完整地描述了抽象机制及其支持的编程风格。

第 4 章和第 5 章概述了标准库，由于标准库主要由用户定义类型组成，它们提供了使用第 2 章和第 3 章所介绍的语言设施和编程技术可以构建什么的示例。

### 2.3.1 结构

构建新类型的第一步通常是将其所需的元素组织成一个数据结构，即 struct：

```cpp
struct Vector {
    int sz;        // number of elements
    double* elem;  // pointer to elements
};
```

Vector 的第一个版本由一个 int 和一个 double* 组成。

Vector 类型的变量可以这样定义：

```cpp
Vector v;
```

然而，它本身没什么用，因为 v 的 elem 指针没有指向任何东西。为了有用，我们必须给 v 一些元素来指向。例如，我们可以这样构造一个 Vector：void vector_init(Vector& v, int s)

```cpp
void vector_init(Vector& v, int s)
{
    v.elem = new double[s]; // allocate an array of s doubles
    v.sz = s;
}
```

也就是说，v 的 elem 成员得到一个由 new 运算符产生的指针，v 的 sz 成员得到元素的数量。Vector& 中的 & 表示我们以非 const 引用传递 v（§2.2.5，§7.7）；这样，vector_init() 就可以修改传递给它的向量。

new 运算符从称为自由存储区（free store）的区域分配内存（也称为动态内存和堆；§11.2）。

Vector 的一个简单用法如下所示：

