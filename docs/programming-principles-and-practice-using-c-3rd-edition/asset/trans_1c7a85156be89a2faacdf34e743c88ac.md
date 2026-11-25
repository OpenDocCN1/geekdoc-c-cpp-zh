

```cpp
class Vector {
/*
   invariant:
   if 0<=n<sz, elem[n] is element n
   sz<=space;
   if sz<space there is space for (space-sz) doubles after elem[sz-1]
*/
   int sz;             // the size
   double* elem;       // pointer to the elements (or 0)
   int space;          // number of elements plus number of free slots
public:
   Vector() : sz{0}, elem{nullptr}, space{0} { }
   explicit Vector(int s) : sz{s}, elem{new double[s]}, space(s)
   {
      for (int i=0; i<sz; ++i) elem[i]=0;  // elements are initialized
   }
   Vector(initializer_list<double> lst);   // list initializer
   Vector& operator=(initializer_list<double> lst); // list assignment
   Vector(const Vector&);                  // copy constructor
   Vector& operator=(const Vector&);       // copy assignment
   Vector(Vector&&);                       // move constructor
   Vector& operator=(Vector&&);            // move assignment
   ~Vector() { delete[] elem; }            // destructor
   double& operator[] (int n) { return elem[n]; }   // access: return reference
   const double& operator[](int n) const { return elem[n]; }
   int size() const { return sz; }
   int capacity() const { return space; }
   void resize(int newsize);               // growth
   void push_back(double d);
   void reserve(int newalloc);
   double* begin() const { return elem; }  // iteration support
   double* end() const { return elem+sz; }
};
bool operator==(Vector& v1, Vector& v2);
bool operator!=(Vector& v1, Vector& v2);
```

注意它具有基本操作（§17.5）：构造函数、默认构造函数、复制操作、移动操作和析构函数。它具有用于访问数据（下标：[]）的操作，用于提供有关该数据的信息（size() 和 capacity()）以及用于控制增长（resize()、push_back() 和 reserve()）的操作。

## 基础练习

编写一个名为 Ptr 的类，其中包含一个名为 p 的 double* 私有成员。按照 §17.5 中描述的方式为 Ptr 提供基本操作。构造函数应接受一个 double 参数，在自由存储区上分配一个 double，将指向它的指针赋值给 p，并将参数复制到 *p 中。为 Ptr 提供一个 operator *，允许读取和写入 *p。测试 Ptr。

## 复习

- [1] 类对象的复制默认含义是什么？
- [2] 类对象复制的默认含义在什么情况下合适？在什么情况下不合适？
- [3] 什么是复制构造函数？
- [4] 什么是复制赋值？
- [5] 什么是移动构造函数？
- [6] 什么是移动赋值？
- [7] 什么是默认构造函数？
- [8] 复制构造函数和移动构造函数有什么区别？
- [9] 复制构造函数和复制赋值有什么区别？
- [10] 什么是浅拷贝？什么是深拷贝？
- [11] vector 的副本与其源相比如何？
- [12] 复制省略（copy elision）的目的是什么？
- [13] 类的基本操作有哪些？
- [14] 什么是显式构造函数？
- [15] 在什么情况下你希望构造函数不是显式的？
- [16] 如何为容器定义遍历？
- [17] 类对象有哪些运算符可能被隐式调用？
- [18] 哪些运算符通常是用户定义的？
- [19] 什么是零规则（rule of zero）？
- [20] 什么是全规则（rule of all）？
- [21] 为什么我们不总是定义一个足够大的 vector 来应对所有情况？
- [22] 哪些 vector 操作可以在构造后改变 vector 的大小？
- [23] reserve() 和 resize() 有什么区别？
- [24] 我们为新 vector 分配多少备用空间？
- [25] 什么时候必须将 vector 元素复制到新位置？
- [26] 复制后 vector 的值是多少？

## 术语

| reserve() | 深拷贝 | 浅拷贝 | 移动赋值 |
|---|---|---|---|
| 容量 | 默认构造函数 | 移动构造 | 列表初始化 |
| 复制赋值 | 基本操作 | begin() | end() |
| 复制构造函数 | 显式构造函数 | && | push_back() |
| resize() | 大小 | 比较 | 遍历 |
| 零规则 | 全规则 | == 和 != | |

## 习题

- [1] 定义一个名为 Matrix 的类，用于表示二维 double 矩阵。构造函数应接受两个整数参数，分别指定行数和列数，例如 Matrix(3,4) 具有 3 行和 4 列。为 Matrix 提供运算符 =（赋值）、==（相等）、[ ]（下标）和 +（对应元素相加）。下标运算符应接受一对索引，例如 m(2,3) 返回第 2 行的第 3 个元素。索引应从零开始。对索引进行范围检查。拒绝对不同维度的两个 Matrix 进行操作。如果编译器不允许 [ ] 有多个参数，请改用 ( )。将 Matrix 的元素存储在一个 vector 中。测试 Matrix。

- [2] 为你的 Matrix 提供 << 和 >>。

- [3] 将 Matrix 的表示设为私有。Matrix 的更完整的成员集合应该是什么？例如，你是否希望有一个 += 运算符？哪些构造函数比较好？列出一张清单，并为每个操作给出简要理由。实现并测试你更完整的 Matrix。

- [4] 实现一个 row(i) 成员函数，返回第 i 行的副本（以 vector 形式）。实现一个 column(i) 成员函数，返回第 i 列的副本（以 vector 形式）。

## 后记

标准库 vector 是由较低级别的内存管理设施（例如指针和数组）构建而成，其主要作用是帮助我们避免那些设施的复杂性。每当我们设计一个类时，都必须考虑基本操作：初始化、复制、移动和销毁。此外，我们还应考虑该类型所需的其他操作。对于大多数类型：== 和 !=。对于容器：列表初始化和赋值、begin()、end() 和 swap()。此类操作的最终目的是为我们提供一个具有连贯且熟悉语义的类型。最后，我们通过添加允许更改 Vector 大小的操作（push_back()、resize() 和 reserve()）大大提高了 Vector 的灵活性。

基本操作允许我们控制对象的生命周期，并在作用域之间移动对象。它是可靠且高效的资源管理的基础。其他运算符允许我们将应用领域中的概念建模为类型或一组类型。这是 C++ 直接支持我们所使用的那种概念、那些在涂鸦板和白板上绘制的实体的基础。

## 模板和异常

> 成功从未终结。
> – 温斯顿·丘吉尔

本章完成了最常见、最有用的 STL 容器 vector 的设计与实现。我们展示了如何指定元素类型为参数的容器，以及如何处理范围错误。惯例一样，所使用的技术具有普遍适用性，而不仅仅局限于 vector 的实现，甚至不局限于容器的实现。这些技术依赖于模板和异常，因此我们展示了如何定义模板，并介绍了良好使用异常的关键资源管理基本技术。在此背景下，我们讨论了名为“资源获取即初始化”（RAII）的通用资源管理技术、资源管理保证，以及标准库资源管理指针 unique_ptr 和 shared_ptr。

- §18.1 模板
- 作为模板参数的类型；泛型编程；概念；容器与继承；值模板参数

- §18.2 泛化 Vector
- 分配器

- §18.3 范围检查和异常
- 旁注：设计考虑；模块 PPP_support

- §18.4 资源和异常
- 潜在的资源管理问题；资源获取即初始化；资源管理保证；Vector 的 RAII

- §18.5 资源管理指针
- 通过移动返回 unique_ptr；shared_ptr

### 18.1 模板

显然，并非所有 vector 都具有相同的元素类型。我们需要 double、温度读数、各种记录、字符串、操作、GUI 按钮、形状、日期、指向窗口的指针等方面的 vector。可能性是无穷无尽的。我们希望能像这样自由地为我们的 Vector 指定元素类型：

```cpp
Vector<double>
Vector<int>
Vector<Month>
Vector<Window>    // Vector of pointers to Windows
Vector<Vector<Records>>    // Vector of Vectors of Records
Vector<char>
```

要做到这一点，我们必须了解如何定义模板。我们从第一天起就使用了模板，但直到现在才有定义模板的需求。标准库提供了迄今为止我们所需要的一切，但我们不能迷信“魔法”，因此必须考察标准库的设计者和实现者是如何提供诸如 vector 类型和 sort() 函数（§21.5）之类的设施的。这不仅仅具有理论意义，因为——惯例一样——标准库所使用的工具和技术对我们自己的代码也非常有用。例如，在第 19 章到第 21 章中，我们展示了如何使用模板来实现标准库容器和算法。

基本上，模板是一种机制，允许程序员将类型用作类或函数的参数。编译器随后在我们提供特定类型作为参数时生成特定的类或函数。

#### 18.1.1 作为模板参数的类型

我们希望将元素类型作为我们的 Vector 的参数。因此，我们采用 Vector 并将 double 替换为 T，其中 T 是一个可以赋予“值”的参数，例如 double、int、string、Vector<Records> 和 Window。引入类型参数 T 的 C++ 表示法是 template<typename T> 前缀，意为“对于所有类型 T”。例如：

```cpp
template<typename T>    // for all types T (just like in math)
class Vector {
    int sz;            // the size
    T* elem;           // a pointer to the elements
    int space;         // size + free space
public:
    Vector(): sz{0}, elem{nullptr}, space{0} { }
    explicit Vector(int s): sz{s}, elem{new T[s]}, space{s}
    {
        for (int i=0; i<sz; ++i) elem[i]=0;    // elements are initialized
    }
    Vector(initializer_list<T>);    // list constructor
    Vector& operator=(initializer_list<T>);    // list assignment
```

