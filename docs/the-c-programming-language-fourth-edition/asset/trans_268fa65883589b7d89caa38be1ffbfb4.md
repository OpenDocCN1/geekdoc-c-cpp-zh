

```
};
```

地址构造函数可能定义如下：

### 8.2.3 结构和类

```cpp
Address::Address(const string& n, int nu, const string& s, const string& t, const string& st, int z)
// 验证邮政编码
    :name{n},
    number{nu},
    street{s},
    town{t}
{
    if (st.size()!=2)
        error("State abbreviation should be two characters");
    state = {st[0],st[1]};
    // 将邮政编码存储为字符
    ostringstream ost;
    // 输出字符串流；参见 §38.4.2
    ost << z;
    // 从整数中提取字符
    string zi {ost.str()};
    switch (zi.size()) {
    case 5:
        zip = {zi[0], zi[1], zi[2], zi[3], zi[4]};
        break;
    case 4:
        // 以 '0' 开头
        zip = {'0', zi[0], zi[1], zi[2], zi[3]};
        break;
    default:
        error("unexpected ZIP code format");
    }
    // ... 检查代码是否合理 ...
}
```

### 8.2.4 结构和数组

当然，我们可以拥有**结构体**的数组，以及包含数组的**结构体**。例如：

```cpp
struct Point {
    int x,y;
};
Point points[3] {{1,2},{3,4},{5,6}};
int x2 = points[2].x;
struct Array {
    Point elem[3];
};
Array points2 {{1,2},{3,4},{5,6}};
int y2 = points2.elem[2].y;
```

将内置数组放入结构体中，允许我们将该数组视为一个对象：我们可以在初始化（包括参数传递和函数返回）以及赋值时复制包含它的结构体。例如：

## 结构体、联合体和枚举

## 第8章

```cpp
Array shift(Array a, Point p)
{
    for (int i=0; i!=3; ++i) {
        a.elem[i].x += p.x;
        a.elem[i].y += p.y;
    }
    return a;
}
```

```cpp
Array ax = shift(points2,{10,20});
```

Array 的表示法有点原始：为什么是 i!=3？为什么要不断重复 .elem[i]？为什么只有 Point 类型的元素？标准库提供了 std::array（§34.2.1），作为固定大小数组作为结构体这一概念的更完整和优雅的发展：

```cpp
template<typename T, size_t N>
struct array { // 简化版（参见 §34.2.1）
    T elem[N];
    T* begin() noexcept { return elem; }
    const T* begin() const noexcept { return elem; }
    T* end() noexcept { return elem+N; }
    const T* end() const noexcept { return elem+N; }
    constexpr size_t size() noexcept;
    T& operator[](size_t n) { return elem[n]; }
    const T& operator[](size_t n) const { return elem[n]; }
    T* data() noexcept { return elem; }
    const T* data() const noexcept { return elem; }
    // ...
};
```

这个数组是一个模板，允许任意数量、任意类型的元素。它还能直接处理异常（§13.5.1.1）和 const 对象（§16.2.9.1）的可能性。使用 array，我们现在可以这样写：

```cpp
struct Point {
    int x,y;
};
```

```cpp
using Array = array<Point,3>; // 3个Point的数组
Array points {{1,2},{3,4},{5,6}};
int x2 = points[2].x;
int y2 = points[2].y;
```

```cpp
Array shift(Array a, Point p)
{
    for (int i=0; i!=a.size(); ++i) {
        a[i].x += p.x;
        a[i].y += p.y;
    }
    return a;
}
```

```cpp
Array ax = shift(points,{10,20});
```

与内置数组相比，std::array 的主要优点是它是一个合适的对象类型（具有赋值等），并且不会隐式转换为指向单个元素的指针：

```cpp
ostream& operator<<(ostream& os, Point p)
{
    cout << '{' << p[i].x << ',' << p[i].y << '}';
}
```

```cpp
void print(Point a[],int s) // 必须指定元素数量
{
    for (int i=0; i!=s; ++i)
        cout << a[i] << '\n';
}
```

```cpp
template<typename T, int N>
void print(array<T,N>& a)
{
    for (int i=0; i!=a.size(); ++i)
        cout << a[i] << '\n';
}
```

```cpp
Point point1[] = {{1,2},{3,4},{5,6}};
// 3 个元素
array<Point,3> point2 = {{1,2},{3,4},{5,6}};
// 3 个元素
void f()
{
    print(point1,4); // 4 是一个错误
    print(point2);
}
```

与内置数组相比，std::array 的缺点是我们无法从初始化器的长度推断元素数量：

```cpp
Point point1[] = {{1,2},{3,4},{5,6}};
// 3 个元素
array<Point,3> point2 = {{1,2},{3,4},{5,6}};
// 3 个元素
array<Point> point3 = {{1,2},{3,4},{5,6}};
// 错误：未给出元素数量
```

### 8.2.5 类型等价性

即使两个结构体拥有相同的成员，它们也是不同的类型。例如： struct S1 { int a; };

```cpp
struct S2 { int a; };
```

S1 和 S2 是两个不同的类型，因此：

```cpp
S1 x;
```

```cpp
S2 y = x; // 错误：类型不匹配
```

结构体也与用作成员的其本身类型不同。例如： S1 x;

```cpp
int i = x; // 错误：类型不匹配
```

每个结构体在程序中都必须具有唯一的定义（§15.2.3）。

### 8.2.6 普通旧式数据

有时，我们希望将对象仅仅视为“普通旧式数据”（内存中连续的字节序列），而不必担心更高级的语义概念，如运行时多态（§3.2.3, §20.3.2）、用户定义的复制语义（§3.3, §17.5）等。这样做通常是为了能够以硬件所能实现的最有效方式移动对象。例如，使用 100 次复制构造函数的调用来复制一个 100 元素数组，速度很可能不如调用 std::memcpy()，后者通常只是使用块移动机器指令。即使构造函数被内联，优化器也可能难以发现这种优化。这种“技巧”在容器（如 vector）和低层 I/O 例程的实现中并不罕见，而且很重要。在高级代码中，它们是不必要的，应该避免使用。

因此，POD（“普通旧式数据”）是一种可以像“纯数据”一样操作的对象，而不必担心类布局或用户定义的构造、复制和移动语义的复杂性。例如：

```cpp
struct S0 {};
// 是一个 POD
struct S1 { int a; };
// 是一个 POD
struct S2 { int a; S2(int aa) : a(aa) {} };
// 不是 POD（没有默认构造函数）
struct S3 { int a; S3(int aa) : a(aa) {} S3() {} };
// 是一个 POD（用户定义的默认构造函数）
struct S4 { int a; S4(int aa) : a(aa) {} S4() = default; };
// 是一个 POD
struct S5 { virtual void f(); /* ... */ };
// 不是 POD（有虚函数）
struct S6 : S1 {};
// 是一个 POD
struct S7 : S0 { int b; };
// 是一个 POD
struct S8 : S1 { int b; };
// 不是 POD（S1 和 S8 中都有数据）
struct S9 : S0, S1 {};
// 是一个 POD
```

为了将对象作为“纯数据”（作为 POD）进行操作，该对象必须：

- 没有复杂的布局（例如，带有 **vptr**；§3.2.3, §20.3.2），
- 没有非标准（用户定义的）复制语义，并且
- 具有平凡的默认构造函数。

显然，我们需要对 POD 的定义进行精确描述，以便我们只在这些优化不会破坏任何语言保证的地方使用它们。形式上（§iso.3.9, §iso.9），POD 对象必须是：

- 标准布局类型，并且
- *可平凡复制类型*，
- *具有平凡默认构造函数的类型*。

一个相关的概念是*平凡类型*，它是一种具有：

- *平凡默认构造函数* 和
- *平凡的* 复制和移动操作

的类型。非正式地说，如果默认构造函数不需要做任何工作（如果需要定义一个，请使用 =default §17.6.1），则是平凡的。

除非满足以下条件，否则类型具有标准布局：

- 具有*非静态*成员或不是标准布局的基类，
- 具有 **virtual** 函数（§3.2.3, §20.3.2），
- 具有 **virtual** 基类（§21.3.5），
- 具有引用类型的成员（§7.7），
- 为非静态数据成员具有多个访问说明符（§20.5），或者
- 阻止重要的布局优化
  - 通过在多个基类中或在派生类和基类中都拥有非静态数据成员，或者
  - 通过拥有与第一个非静态数据成员相同类型的基类。

基本上，标准布局类型是指其布局在 C 中有明显等价物，并且属于常见的 C++ 应用程序二进制接口（ABI）所能处理的并集的类型。

除非具有非平凡的复制操作、移动操作或析构函数（§3.2.1.2, §17.6），否则类型是可平凡复制的。非正式地说，如果复制操作可以作为按位复制实现，则是平凡的。那么，什么使复制、移动或析构函数非平凡？

- 它是用户定义的。
- 其类具有虚函数。
- 其类具有虚基类。
- 其类具有非平凡的基类或成员。

