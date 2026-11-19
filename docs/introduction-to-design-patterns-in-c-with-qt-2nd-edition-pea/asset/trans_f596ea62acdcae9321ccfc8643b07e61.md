

```
g();
f();
}
```

### 输出:

```
f from A
g from B
f from A
```

- 1 声明—将 A::f() 引入作用域。
- 2 将 B 中的所有内容引入作用域。
- 3 可以。
- 4 歧义！

**提示**

为确保各个命名空间的名称唯一，程序员有时需要生成极长的命名空间名称。您可以使用类似下面的命令为长命名空间名称轻松引入别名：

`namespace xyz = verylongcomplicatednamespacename;`

### 20.4.1 匿名命名空间

没有名称的命名空间是一个 **匿名命名空间**。这类似于 `static` 全局变量或文件作用域标识符。从该点起直到文件末尾均可访问。7

示例 20.15 展示了匿名命名空间如何消除对 `static` 全局变量的需求。

除非它出现在另一个命名空间内部（语言允许这样做），在这种情况下，作用域会被其封闭命名空间的括号进一步缩小。

### 示例 20.15 src/namespace/anonymous.h

```
namespace {
const int MAXSIZE = 256;
}

void f1() {
int s[MAXSIZE];
}
```

### 20.4.2 开放命名空间

任何命名空间定义都是 **开放** 的，这意味着您可以通过声明一个同名但包含新项目的第二个命名空间，向现有命名空间添加成员。新项目将按照编译器遇到命名空间声明的顺序追加到命名空间中。

类与命名空间类似，但类不是开放的，因为它们必须作为对象创建的模式。

using 指令不会扩展其使用所在的作用域；它将指定命名空间中的名称导入当前作用域。

本地定义的名称优先于来自 *命名空间* 的名称（后者仍可使用作用域解析运算符访问）。

### 20.4.3 命名空间、静态对象和 extern

在命名空间内声明的对象隐式为 *静态*，这意味着它们在整个应用程序中只创建一次。一个 *静态* 对象的初始化必须且只能存在于一个 C++ 模块中。要声明（而非定义）一个 *静态*（全局或 *命名空间*）对象，请使用关键字 *外部*。8 示例 20.16 展示了如何声明 *命名空间* 变量。

### 示例 20.16 src/qstd/qstd.h

```
[ ... ]
namespace qstd {

    // declared but not defined:
```

*即使在命名空间内部！*

```
extern QTextStream cout;
extern QTextStream cin;
extern QTextStream cerr;

// function declarations:
bool yes(QString yesNoQuestion);
bool more(QString prompt);
int promptInt(int base = 10);
double promptDouble();
void promptOutputFile(QFile& outfile);
void promptInputFile(QFile& infile);
};
{ . . . . }
```

函数和类可以在命名空间的头文件中声明或定义。但是，命名空间中的每个顶级对象（即非命名空间函数局部的对象）如果未在头文件中定义，则必须在 .cpp 文件中定义，如示例 20.17 所示。

### 示例 20.17 src/qstd/qstd.cpp

```
[ . . . . ]
QTextStream qstd::cout(stdout, QIODevice::WriteOnly);
QTextStream qstd::cin(stdin, QIODevice::ReadOnly);
QTextStream qstd::cerr(stderr, QIODevice::WriteOnly);

/* Namespace members are like static class members */
bool qstd::yes(QString question) {
    QString ans;
    cout << QString("* %1 [y/n] ?").arg(question);
    cout.flush();
    ans = cin.readLine();
    return (ans.startsWith("Y", Qt::CaseInsensitive));
}
```

### 20.5 复习问题

- 1. 什么是作用域？哪些“东西”具有作用域？
- 2. 什么是存储类？哪些“东西”具有存储类？
- 3. 静态对象何时初始化？请务必同时考虑全局对象和块作用域对象。
- 4. `const` 如何充当作用域修饰符？
- 5. `extern` 是什么意思？
- 6. 关键字 `static` 根据其使用位置具有多种含义。
  - a. 解释如何将 `static` 用作作用域修饰符。
  - b. 解释如何将 `static` 用作存储类修饰符。
  - c. 举出关键字 `static` 的另一种用法。
- 7. 在 `namespace` 中定义的对象的存储类是什么？
- 8. 使用关键字 `register` 声明的对象的指针有什么特别之处？
- 9. `class` 和 `namespace` 之间有什么区别？
- 10. 如果要在 `namespace` 的头文件中声明（而非定义）一个对象，必须做什么？

## 内存访问

数组和指针是 C 程序的低级构建块，可提供对硬件内存的快速访问。本章讨论了组织和访问内存的不同方式。

直接操作内存存在一些严重风险，需要良好的实践和彻底的测试来避免严重错误。不当使用指针和动态内存可能导致因堆损坏和内存泄漏而引起的程序崩溃。堆损坏尤其难以调试，因为它通常会导致 **段错误**，使程序在代码中某个可能远离堆损坏发生点的位置停止。

Qt 和标准库容器类都允许安全地使用动态内存，而不会对性能产生不利影响。1 安全因素来自每个容器 API 的精心设计，以便不允许可能产生内存问题的操作。

Qt 提供了许多容器，从第 6.8 节讨论的高级模板类到 QBitArray 和 QByteArray 等低级容器。

1 在后文中，每当我们使用术语 container 而无进一步限定时，指的是 Qt 或标准库容器。

通常，在编写重用这些容器的应用程序时，可以完全避免使用数组。当 Qt 不可用，或当您需要编写 C 代码的接口时，您可能需要使用数组和指针并直接操作分配的内存。

现代软件通常具有色彩鲜艳的图形和声音，这些需要快速处理才能正常运行。这通常意味着必须大量使用动态内存。典型计算设备上有海量的内存和二级存储——这些数量在几年前还难以想象。但是，图形、动画和声音都需要大量内存，必须小心高效地处理。这就是为什么我们关注内存资源的正确管理以及管理不当的严重后果。

### 21.1 指针病理

在第 1.15 节中，我们介绍了指针并演示了使用指针的一些基础知识。我们现在来看两个简短的代码示例，以演示当指针处理不当时可能发生的一些奇怪且危险的事情。示例 21.1 展示了声明指针的许多方式中的几种。

### 示例 21.1 src/pointers/pathology/pathologydecl1.cpp

```
[ . . . ]

int main() {
    int a, b, c;
    int * d, e, f;
    int * g, *h;
    int * i, * j;
    return 0;
}
```

- 1 如预期，此行创建三个 int。
- 2 此行创建一个指向 int 的指针和两个 int。
- 3 此行创建两个指向 int 的指针。
- 4 此行也创建两个指向 int 的指针。

初学者会原谅自己认为 main() 的第二行创建了三个指针——毕竟，在第一行中，类似的语法创建了三个整数。但是，当多个变量在同一行上声明时，* 类型修饰符仅应用于紧随其后的变量，而不应用于其前面的类型。这就是为什么我们建议为每个指针单独声明（在单独一行上）。示例 21.2 包含三组语句。

### 示例 21.2 src/pointers/pathology/pathologydecl2.cpp

```
[ . . . ]
int main() {
    int myint = 5;
    int* ptr1 = &myint,
    cout << "*ptr1 = " << *ptr1 << endl;
    int anotherint = 6;

    // ptr1 = &anotherint;
    1
    int* ptr2;
    cout << "*ptr2 = " << *ptr2 << endl;
    *ptr2 = anotherint;
    2
    3
    int yetanotherint = 7;
    int* ptr3;
    ptr3 = &yetanotherint;
    4
    cout << "*ptr3 = " << *ptr3 << endl;
    *ptr1 = *ptr2;
    5
    cout << "*ptr1 = " << *ptr1 << endl;

    return 0;
}
[ . . . ]
```

- 1 错误，无法将 int* 转换为 int。
- 2 未初始化的指针。
- 3 结果不可预测。
- 4 常规赋值。
- 5 危险的赋值！

这段代码说明了一些严重的指针问题，其中最糟糕的问题编译器无法检测出来。第一个问题仅仅是类型不匹配。

