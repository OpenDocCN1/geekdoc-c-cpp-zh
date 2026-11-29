

```
double read_and_sum(int s)
// read s integers from cin and return their sum; s is assumed to be positive
{
    Vector v;
    vector_init(v, s); // allocate s elements for v
    for (int i = 0; i != s; ++i)
        cin >> v.elem[i]; // read into elements
    double sum = 0;
    for (int i = 0; i != s; ++i)
        sum += v.elem[i]; // take the sum of the elements
    return sum;
}
```

要让我们的 **Vector** 像标准库 **vector** 那样优雅灵活，还有很长的路要走。

特别地，**Vector** 的使用者必须了解 **Vector** 表示形式的每一个细节。本章其余部分和下一章将逐步改进 **Vector**，以此作为语言特性和技术的示例。

第 4 章介绍标准库 **vector**，它包含许多出色的改进；第 31 章则结合其他标准库设施介绍完整的 **vector**。

我以 **vector** 和其他标准库组件为例

-   说明语言特性和设计技术，以及
-   帮助你学习并使用标准库组件。

不要重新发明标准库组件，比如 vector 和 string；直接使用它们。

我们使用 .（点）通过名称（以及通过引用）访问 struct 成员，使用 -> 通过指针访问 struct 成员。例如：

```
void f(Vector v, Vector& rv, Vector* pv)
{
    int i1 = v.sz;      // access through name
    int i2 = rv.sz;     // access through reference
    int i3 = pv->sz;    // access through pointer
}
```

### 2.3.2 类

将数据与对其进行的操作分开指定有其优点，例如可以以任意方式使用数据。然而，要让用户定义类型具备“真正的类型”所期望的所有性质，表示形式与操作之间需要更紧密的联系。特别地，我们通常希望让表示形式对用户不可访问，以便于使用、保证数据使用的一致性，并允许我们日后改进表示形式。要做到这一点，我们必须区分类型的接口（供所有人使用）与其实现（实现可以访问那些原本不可访问的数据）。实现这一点的语言机制称为类（class）。类被定义为拥有一组成员，这些成员可以是数据成员、函数成员或类型成员。接口由类的 public 成员定义，而 private 成员只能通过该接口访问。例如：

```
class Vector {
public:
    Vector(int s) : elem{new double[s]}, sz{s} { }
    // construct a Vector
    double& operator[](int i) { return elem[i]; }
    // element access: subscripting
    int size() { return sz; }
private:
    double* elem; // pointer to the elements
    int sz;
    // the number of elements
};
```

有了这些，我们就可以定义一个新类型 Vector 的变量：

```
Vector v(6);
```

```
// A Vector with 6 elements
```

我们可以用图形来展示一个 Vector 对象：

Vector:

elem:

- 0:
- 1:
- 2:
- 3:
- 4:
- 5:

sz:

6

基本上，Vector 对象是一个“句柄”，它包含一个指向元素的指针（elem）加上元素的个数（sz）。元素的个数（示例中为 6）可以因 Vector 对象而异，同一个 Vector 对象在不同时刻也可以有不同的元素个数（§3.2.1.3）。然而，Vector 对象本身的大小始终不变。这就是 C++ 中处理可变数量信息的基本技术：一个固定大小的句柄指向“别处”的可变数量的数据（例如，new 分配的空闲存储区上的数据；§11.2）。如何设计和使用的这类对象是第 3 章的主题。

在这里，Vector 的表示形式（成员 elem 和 sz）只能通过 public 成员提供的接口访问：Vector()、operator[]() 和 size()。§2.3.1 中的 read_and_sum() 示例简化为：

```
double read_and_sum(int s)
{
    Vector v(s);
    // make a vector of s elements
    for (int i = 0; i != v.size(); ++i)
        cin >> v[i]; // read into elements
    double sum = 0;
    for (int i = 0; i != v.size(); ++i)
        sum += v[i]; // take the sum of the elements
    return sum;
}
```

与其类同名的“函数”称为构造函数（constructor），即用于构造类对象的函数。因此，构造函数 Vector() 取代了 §2.3.1 中的 vector_init()。与普通函数不同，构造函数保证会被用于初始化其类的对象。因此，定义构造函数消除了类的变量未初始化的问题。

Vector(int) 定义了如何构造 Vector 类型的对象。特别地，它指出构造需要一个整数。该整数用作元素的个数。构造函数使用成员初始化列表来初始化 Vector 的成员：

```
:elem{new double[s]}, sz{s}
```

也就是说，我们首先用从空闲存储区获得的指向 s 个 double 类型元素的指针初始化 elem。然后，我们将 sz 初始化为 s。

通过下标函数 operator[] 提供对元素的访问。它返回对相应元素的引用（一个 double&）。

提供 size() 函数用于向用户给出元素的个数。

显然，错误处理完全缺失，但我们将在 §2.4.3 中回到这个问题。同样，我们没有提供“归还”由 new 获取的 double 数组的机制；§3.2.1.2 展示了如何使用析构函数优雅地做到这一点。

### 2.3.3 枚举

除了类之外，C++ 还支持一种简单的用户定义类型形式，我们可以为它列举出各个值：

```
enum class Color { red, blue, green };
```

```
enum class Traffic_light { green, yellow, red };
```

```
Color col = Color::red;
```

```
Traffic_light light = Traffic_light::red;
```

注意，枚举值（例如 red）位于其 enum class 的作用域内，因此可以在不同的 enum class 中重复使用而不会混淆。例如，Color::red 是 Color 的 red，它与 Traffic_light::red 不同。

枚举用于表示小型的整数值集合。使用它们可以使代码比不使用符号化（且便于记忆）的枚举值名称时更可读、更不易出错。

enum 后面的 class 指定该枚举是强类型的，并且其枚举值是有作用域的。作为独立的类型，enum class 有助于防止意外误用常量。特别地，我们不能混用 Traffic_light 和 Color 的值：

```
Color x = red;
// error: which red?

Color y = Traffic_light::red; // error: that red is not a Color

Color z = Color::red;
// OK
```

同样，我们不能隐式地混用 Color 和整数值：

```
int i = Color::red;
// error: Color::red is not an int

Color c = 2;
// error: 2 is not a Color
```

如果你不想显式限定枚举值名称，并且希望枚举值是 int（无需显式转换），你可以从 enum class 中去掉 class，得到一个“普通枚举”（§8.4.2）。

默认情况下，enum class 只定义了赋值、初始化和比较（例如 == 和 <；§2.2.2）。然而，枚举是一种用户定义类型，因此我们可以为它定义运算符：

```
Traffic_light& operator++(Traffic_light& t)
// prefix increment: ++
{
    switch (t) {
    case Traffic_light::green: return t = Traffic_light::yellow;
    case Traffic_light::yellow: return t = Traffic_light::red;
    case Traffic_light::red: return t = Traffic_light::green;
    }
}
```

```
Traffic_light next = ++light;
// next becomes Traffic_light::green
```

C++ 还提供了一种类型强度较弱的“普通”枚举（§8.4.2）。

### 2.4 模块化

一个 C++ 程序由许多单独开发的部分组成，例如函数（§2.2.1、第 12 章）、用户定义类型（§2.3、§3.2、第 16 章）、类层次（§3.2.4、第 20 章）和模板（§3.4、第 23 章）。管理这些的关键在于明确定义各部分之间的交互。第一个也是最重要的步骤是区分一个部分的接口与其实现。在语言层面，C++ 用声明来表示接口。声明指定了使用一个函数或类型所需的一切。例如：double sqrt(double);

```
// the square root function takes a double and returns a double
```

```
class Vector {
public:
    Vector(int s);
    double& operator[](int i);
    int size();
private:
    double* elem; // elem points to an array of sz doubles
    int sz;
};
```

这里的关键点是，函数体，即函数定义，位于“别处”。对于这个例子，我们可能也希望 Vector 的表示形式位于“别处”，但我们稍后才会处理这一点（抽象类型；§3.2.2）。sqrt() 的定义将如下所示：double sqrt(double d)

```
// definition of sqrt()
```

