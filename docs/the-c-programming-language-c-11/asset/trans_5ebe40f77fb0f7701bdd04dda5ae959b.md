

```cpp
class Triangle : public Shape {
    // ...
};
```

```cpp
void f(set<Shape*>& s)
{
    // ...
    s.insert(new Triangle{p1,p2,p3});
}
```

```cpp
void g(set<Circle*>& s)
{
    f(s); // error: type mismatch: s is a set<Circle*>, not a set<Shape*>
}
```

这段代码无法编译，因为没有从 `set<Circle*>&` 到 `set<Shape*>&` 的内置转换。也不应该有。`set<Circle*>` 的成员都是 `Circle` 这一保证，使我们能够安全且高效地对该集合的成员应用 `Circle` 特定的操作，例如确定半径。如果允许将 `set<Circle*>` 视为 `set<Shape*>`，我们就无法再维持这一保证。例如，`f()` 会将一个 `Triangle*` 插入其 `set<Shape*>` 参数中。如果 `set<Shape*>` 可能是一个 `set<Circle*>`，那么 `set<Circle*>` 只包含 `Circle` 的基本保证就会被违反。

从逻辑上讲，我们可以将不可变的 `set<Circle*>` 视为不可变的 `set<Shape*>`，因为当我们无法修改集合时，向其中插入不合适元素的问题不会发生。也就是说，我们可以提供从 `const set<Circle*>` 到 `const set<const Shape*>` 的转换。语言默认不这样做，但 `set` 的设计者可以这样做。

数组与基类的组合尤其糟糕，因为内置数组不提供容器所具有的类型安全。例如：

```cpp
void maul(Shape* p, int n) // Danger!
{
    for (int i=0; i!=n; ++i)
        p[i].draw(); // looks innocent; it is not
}
```

```cpp
void user()
{
    Circle image[10]; // an image is composed of 10 Circles
    // ...
    maul(image,10); // "maul" 10 Circles
    // ...
}
```

我们如何用 `image` 调用 `maul()`？首先，`image` 的类型从 `Circle[]` 转换（退化）为 `Circle*`。接着，`Circle*` 转换为 `Shape*`。数组名隐式转换为指向数组首元素的指针是 C 风格编程的基础。同样，派生类指针向基类指针的隐式转换是面向对象编程的基础。两者结合，就为灾难提供了机会。

在上面的示例中，假设 Shape 是一个大小为 4 的抽象类，而 Circle 添加了中心和半径。那么 sizeof(Circle)>=sizeof(Shape)，当我们查看 image 的布局时，会发现类似这样的情况：

| user() 视图: | image[0] | image[1] | image[2] | image[3] |
|---|---|---|---|---|
| maul() 视图: | p[0] | p[1] | p[2] | p[3] |

当 maul() 尝试在 p[1] 上调用虚函数时，预期位置没有虚函数指针，调用会立即毫无希望地失败。

请注意，造成这场灾难不需要任何显式强制转换：

- 优先使用容器而非内置数组。
- 将诸如 `void f(T* p, int count)` 这样的接口视为高度可疑；当 `T` 可以是基类且 `count` 是元素计数时，麻烦就在前方等待。
- 将 `.`（点）视为可疑，当它应用于应该是运行时多态的对象时，除非它显然应用于引用。

### 27.2.2 模板转换

同一模板生成的类之间不能有任何默认关系。然而，对于某些模板，我们希望表达这种关系。例如，当我们定义指针模板时，希望反映所指对象之间的继承关系。成员模板（§23.4.6）允许我们在需要时指定许多这样的关系。请考虑：

```cpp
template<typename T>
class Ptr {        // pointer to T
    T* p;
public:
    Ptr(T*);
    Ptr(const Ptr&);        // copy constructor
    template<typename T2>
    explicit operator Ptr<T2>();    // convert Ptr<T> to Ptr<T2>
    // ...
};
```

我们希望为这些用户定义的 Ptr 定义转换运算符，以提供我们对内置指针所习惯的继承关系。例如：

```cpp
void f(Ptr<Circle> pc)
{
    Ptr<Shape> ps (pc);    // should work
    Ptr<Circle> pc2 (ps);    // should give error
}
```

我们希望仅当 Shape 确实是 Circle 的直接或间接公有基类时才允许第一个初始化。一般来说，我们需要定义转换运算符，使得 Ptr<T> 到 Ptr<T2> 的转换仅在 T* 可以赋值给 T2* 时才被接受。可以这样做：

```cpp
template<typename T>
template<typename T2>
Ptr<T>::operator Ptr<T2>()
{
    return Ptr<T2>(p);
}
```

return 语句仅在 p（即 T*）可以作为 Ptr<T2>(T2*) 构造函数的参数时才能编译。因此，如果 T* 可以隐式转换为 T2*，则 Ptr<T> 到 Ptr<T2> 的转换将起作用。例如，我们现在可以写：

```cpp
void f(Ptr<Circle> pc)
{
    Ptr<Shape> ps(pc); // OK: can convert Circle* to Shape*
    Ptr<Circle> pc2(ps); // error: cannot convert Shape* to Circle*
}
```

请务必只定义逻辑上有意义的转换。如果存疑，请使用命名转换函数，而不是转换运算符。命名转换函数提供的歧义机会更少。

模板及其模板成员的模板参数列表不能合并。例如：

```cpp
template<typename T, typename T2> // error
Ptr<T>::operator Ptr<T2>()
{
    return Ptr<T2>(p);
}
```

解决此问题的另一种方案是使用类型特征和 enable_if()（§28.4）。

## 27.3 类模板层次结构

使用面向对象技术时，基类通常用于为一组派生类提供通用接口。可以使用模板来参数化这样的接口，一旦这样做，就很诱人用相同的模板参数来参数化整个派生类层次结构。例如，我们可以用提供目标输出“设备”抽象的类型来参数化经典的形状示例（§3.2.4）：

```cpp
template<typename Color_scheme, typename Canvas> // questionable example
class Shape {
    // ...
};
```

```cpp
template<typename Color_scheme, typename Canvas>
class Circle : public Shape {
    // ...
};
```

```cpp
template<typename Color_scheme, typename Canvas>
class Triangle : public Shape {
    // ...
};

void user()
{
    auto p = new Triangle<RGB,Bitmapped<{(0,0),(0,60),(30,sqrt(60-60-30))}}>;
    // ...
}
```

沿着这个思路，通常是习惯于面向对象编程的程序员在看到类似 vector<T> 的东西后的第一个想法。然而，在混合面向对象和泛型技术时，建议保持谨慎。

照此编写，这个参数化的形状层次结构对于实际使用来说过于冗长。可以使用默认模板参数（§25.2.5）来解决这个问题。然而，冗长不是主要问题。如果程序中只使用一种 Color_scheme 和 Canvas 的组合，生成的代码量几乎与未参数化的等价代码完全相同。“几乎”是因为编译器会抑制类模板中未使用的非虚成员函数定义的代码生成。然而，如果程序中使用了 N 种 Color_scheme 和 Canvas 的组合，每个虚函数的代码都会被复制 N 次。由于图形层次结构可能有许多派生类、许多成员函数和许多复杂的函数，结果很可能是大规模的代码膨胀。特别是，编译器无法知道某个虚函数是否被使用，因此必须为所有此类函数以及此类函数调用的所有函数生成代码。用许多虚成员函数来参数化一个庞大的类层次结构通常是个糟糕的主意。

对于这个形状示例，Color_scheme 和 Canvas 参数不太可能对接口产生太大影响：大多数成员函数不会将它们作为函数类型的一部分。这些参数是泄露到接口中的“实现细节”——可能带来严重的性能影响。真正需要这些参数的并不是整个层次结构，而是少数几个配置函数和（很可能）少数几个底层绘制/渲染函数。通常不建议“过度参数化”（§23.4.6.3）；尽量避免只影响少数成员的参数。如果只有少数成员函数受某个参数影响，请尝试将这些函数作为带有该参数的函数模板。例如：

```cpp
class Shape {
    template<typename Color_scheme, typename Canvas>
    void configure(const Color_scheme&, const Canvas&);
    // ...
};
```

如何在不同类和不同对象之间共享配置信息是另一个问题。显然，如果不将 Shape 本身参数化为 Color_scheme 和 Canvas，我们就不能简单地在 Shape 中存储 Color_scheme 和 Canvas。一种解决方案是让 configure() 将 Color_scheme 和 Canvas 中的信息“翻译”为一组标准配置参数（例如，一组整数）。另一种解决方案是给 Shape 添加一个 Configuration 成员，其中 Configuration 是提供配置信息通用接口的基类。

