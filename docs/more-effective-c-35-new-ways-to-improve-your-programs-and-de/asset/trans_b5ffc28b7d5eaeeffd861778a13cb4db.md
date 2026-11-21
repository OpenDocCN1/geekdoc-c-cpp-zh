

是，removeReference 通过删除 this 来销毁对象。只有当对象是通过调用 new 分配时，这才是安全的操作，因此我们需要某种方法来确保 RCObjects 仅以这种方式创建。

在这种情况下，我们通过约定来做到这一点。RCObject 设计用于作为引用计数值对象的基类，而这些值对象应仅由智能 RCPtr 指针引用。此外，值对象应仅由意识到值正在共享的应用程序对象实例化；描述值对象的类永远不应可供一般使用。在我们的示例中，值对象的类是 StringValue，我们通过将其设为 String 中的私有类来限制其使用。只有 String 可以创建 StringValue 对象，因此 String 类的作者有责任确保所有此类对象都通过 new 分配。

因此，我们针对 RCObjects 只能在堆上创建这一约束的方法是，将遵守该约束的责任分配给一组明确定义的类，并确保只有这组类可以创建 RCObjects。没有可能让随意的客户端意外（或恶意地）以不当方式创建 RCObjects。我们限制创建引用计数对象的权利，当我们授予该权利时，会明确说明它伴随着遵循对象创建规则的相应责任。

## 第 30 条：代理类。

虽然你的亲戚可能是一维的，但世界一般来说不是。不幸的是，C++ 尚未认识到这一事实。至少，在语言对数组的支持中，几乎没有证据表明如此。你可以在 FORTRAN、BASIC，甚至 COBOL 中创建二维、三维——哎呀，你可以创建 n维——数组（好吧，FORTRAN 只允许最多七个维度，但我们不必计较），但你能在 C++ 中做到吗？只能有时做到，而且即便如此也只能算是勉强。

以下是合法的：

```
int data[10][20]; // 2D array: 10 by 20
```

然而，使用变量作为维度大小的相应结构则不合法：

```
void processInput(int dim1, int dim2)
{
    int data[dim1][dim2]; // error! array dimensions
    ... // must be known during
} // compilation
```

对于基于堆的分配，甚至也不合法：

```
int *data =
new int[dim1][dim2]; // error!
```

## 实现二维数组

多维数组在 C++ 中和在其他任何语言中一样有用，因此找到一种为其提供不错支持的方法很重要。通常的方法是 C++ 中的标准做法：创建一个类来表示我们需要但语言本身缺失的对象。因此，我们可以为二维数组定义一个类模板：

```
template<class T>
class Array2D {
public:
    Array2D(int dim1, int dim2);
    ...
};
```

现在我们可以定义想要的数组了：

```
Array2D<int> data(10, 20); // fine
Array2D<float>* data =
    new Array2D<float>(10, 20); // fine
void processInput(int dim1, int dim2)
{
    Array2D<int> data(dim1, dim2); // fine
    ...
}
```

然而，使用这些数组对象并不那么简单直接。为了遵循 C 和 C++ 的宏大语法传统，我们希望能够使用方括号来为数组建立索引，

```
cout << data[3][6];
```

但是，我们该如何在 Array2D 中声明索引运算符来实现这一点呢？

我们的第一反应可能是声明 operator[][] 函数，像这样：

```
template<class T>
class Array2D {
public:
// declarations that won't compile
T& operator[][](int index1, int index2);
const T& operator[][](int index1, int index2) const;
...
};
```

然而，我们很快就会学会克制这种冲动，因为根本不存在 operator[][] 这一说，也别指望编译器会忘记这一点。（有关运算符的完整列表，包括可重载和不可重载的运算符，请参见第 7 条。）我们不得不采取其他方法。

如果你能忍受这种语法，可以效仿许多使用圆括号为数组建立索引的编程语言。要使用圆括号，只需重载 operator()：

```
template<class T>
class Array2D {
public:
// declarations that will compile
T& operator()(int index1, int index2);
const T& operator()(int index1, int index2) const;
...
};
```

客户端随后这样使用数组：
cout << data(3, 6);

这很容易实现，也很容易推广到任意多个维度。缺点是你的 Array2D 对象不再看起来像内置数组了。事实上，上述对 data 中元素 (3, 6) 的访问，表面上看就像一个函数调用。

如果你拒绝让你的数组看起来像 FORTRAN（那样），你可能会再次考虑使用方括号作为索引运算符的想法。虽然不存在 operator[][] 这一说，但编写看似使用它的代码仍然是合法的：

```
int data[10][20];
...
cout << data[3][6]; // fine
```

怎么回事？

事情是这样的：变量 `data` 根本不是真正的二维数组，而是一个包含 10 个元素的一维数组。这 10 个元素中的每一个本身都是一个包含 20 个元素的数组，因此表达式 `data[3][6]` 实际上意味着 `(data[3])[6]`，即 `data` 的第四个元素所代表的数组中的第七个元素。简而言之，第一次应用方括号得到的值是另一个数组，因此第二次应用方括号从该次级数组中获取一个元素。

我们可以通过重载 operator[] 来返回一个名为 Array1D 的新类的对象，从而在我们的 Array2D 类中玩同样的把戏。然后我们可以在 Array1D 中再次重载 operator[] 以返回原始二维数组中的一个元素：

```
template<class T>
class Array2D {
public:
    class Array1D {
    public:
        T& operator[](int index);
        const T& operator[](int index) const;
        ...
    };
    Array1D operator[](int index);
    const Array1D operator[](int index) const;
    ...
};
```

随后以下代码就合法了：

```
Array2D<float> data(10, 20);
...
cout << data[3][6]; // fine
```

在这里，`data[3]` 产生一个 Array1D 对象，而对该对象的 operator[] 调用会产生原始二维数组中位置 (3, 6) 处的 float 值。

Array2D 类的客户端无需了解 Array1D 类的存在。后者类的对象代表一维数组对象，在概念上，对于 Array2D 的客户端来说，这些对象并不存在。这样的客户端编程时，就像在使用真实、活生生、名副其实的二维数组一样。Array2D 的客户端无需关心那些对象必须（为了满足 C++ 的古怪特性）在语法上与其他一维数组的一维数组兼容。

每个 Array1D 对象代表一个一维数组，该数组在 Array2D 客户端使用的概念模型中不存在。代表其他对象的对象通常称为代理对象，产生代理对象的类通常称为代理类。在此示例中，Array1D 是一个代理类。其实例代表在概念上不存在的一维数组。（代理对象和类的术语远非通用；此类类的对象有时也被称为代用品。）

## 通过 operator[] 区分读取与写入

使用代理来实现其实例表现得像多维数组的类是常见的做法，但代理类的灵活性远不止于此。例如，第 5 条展示了如何使用代理类来防止单参数构造函数被用于执行不需要的类型转换。然而，在代理类的各种用途中，最受推崇的是通过 operator[] 帮助区分读取与写入。

考虑一个支持 operator[] 的引用计数字符串类型。这种类型在第 29 条中已详细探讨。如果引用计数背后的概念已经从你脑中淡忘，那么现在熟悉该条中的材料会是个好主意。

支持 operator[] 的字符串类型允许客户端编写如下代码：

```
String s1, s2;        // a string-like class; the
                      // use of proxies keeps this
                      // class from conforming to
                      // the standard string
                      // interface
...
cout << s1[5];        // read s1
s2[5] = 'x';          // write s2
s1[3] = s2[8];        // write s1, read s2
```

请注意，operator[] 可以在两种不同的上下文中调用：读取字符或写入字符。读取称为右值用法；写入称为左值用法。（这些术语来自编译器领域，其中左值位于赋值语句的左侧，右值位于右侧。）一般来说，将对象用作左值意味着可能对其进行修改的方式使用它，而将对象用作右值意味着不能对其进行修改的方式使用它。

我们希望区分 operator[] 的左值和右值用法，因为特别是对于引用计数数据结构，读取的实现成本可能远低于写入。如第 29 条所讨论的——

