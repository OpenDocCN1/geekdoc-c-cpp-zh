

我们成功地将 3 个 double 从 fill() 移出到其调用者中，代价是 4 次单字赋值。如果我们将 100,000 个 double 从 fill() 移出，代价也会相同。

在这种情况下，编译器可以想出更好的方法，而且有些编译器几十年来一直这样做。它只是在 vec 的位置构造 res。这样，就永远不会有一个单独的 res 需要复制。这称为复制省略。但是，为了避免在每种情况下都进行复制，我们需要在 C++ 代码中表达这样的移动。怎么做？我们定义移动操作来补充复制操作：

```
class Vector {
    int sz;
    double* elem;
public:
    Vector(Vector&& arg);        // move constructor
    Vector& operator=(Vector&& arg); // move assignment
    // ...
};
```

这种古怪的 && 记法称为右值引用。我们用它来定义移动操作。请注意，移动操作不接受 const 参数；也就是说，我们写 (Vector&&) 而不是 (const Vector&)。移动操作的部分目的是修改源对象，使其变为“空”。移动操作的定义通常很简单。它们往往比其复制等价物更简单、更高效。对于 Vector，我们得到

```
Vector::Vector(Vector&& arg)     // copy arg’s elem and sz
    :sz{arg.sz}, elem{arg.elem}
{
    arg.sz = 0;         // make arg the empty Vector
    arg.elem = nullptr;
}
```

```
Vector& Vector::operator=(Vector&& arg)    // move arg to this Vector
{
    if (this != &arg) {     // protect against self-assignment (e.g., v=v)
        delete[] elem;      // deallocate old space
        elem = arg.elem;    // copy arg’s elem and sz
        sz = arg.sz;
        arg.elem = nullptr; // make arg the empty Vector
        arg.sz = 0;
    }
    return *this;           // return a self-reference (§15.8)
}
```

通过定义移动构造函数，我们可以轻松且廉价地移动大量信息，例如包含许多元素的 vector。再考虑一下：

```
Vector fill(istream& is)
{
    Vector res;             // assuming we have a default constructor (§17.5)
    for (double x; is>>x;) // assuming support for range-for (§17.6)
        res.push_back(x); // assuming we have a Vector::push_back (§17.8.4)
    return res;
}
```

移动构造函数被隐式地用于实现返回。编译器知道即将返回的局部值 (res) 即将超出作用域，因此可以从它移动，而不是复制。

移动构造函数的重要性在于，我们不必处理指针或引用就能从函数中获取大量信息。考虑这个有缺陷（但常见）的替代方案：

```
Vector& fill2(istream& is)
{
    Vector* res = new Vector;
    for (double x; is>>x;)
        res->push_back(x);
    return res;
}
```

```
void use2()
{
    Vector& vec = fill2(cin);
    // ... use vec ...
    delete vec;
}
```

现在我们必须记住删除 Vector。如 §15.4.5 所述，删除放置在自由存储区上的对象并不像看起来那样容易做到一致且正确。

## 17.5 必要操作

我们现在已经可以讨论如何决定一个类应该有哪些构造函数、是否应该有析构函数，以及是否需要提供复制和移动操作。有七个必要操作需要考虑：

- 一个或多个参数的构造函数
- 默认构造函数 (§17.5)
- 复制构造函数（复制同类型对象；§17.4.1）
- 复制赋值（复制同类型对象；§17.4.2）
- 移动构造函数（移动同类型对象；§17.4.4）
- 移动赋值（移动同类型对象；§17.4.4）
- 析构函数 (§15.5)

通常，我们需要一个或多个接受初始化对象所需参数的构造函数。例如：

```
string s {"cat.jpg"}; // initialize s to the character string "cat.jpg"
Image ii {Point{200,300},"cat.jpg"}; // initialize a Point with the coordinates(200,300),
// then display the contents of file cat.jpg at that Point
```

初始化器的含义/用法完全由构造函数决定。标准 string 的构造函数使用字符串作为初始值，而 Image 的构造函数则使用该字符串作为要打开的文件名。通常，我们使用构造函数来建立不变式（§8.4.3）。如果我们无法为类定义其构造函数可以建立的良好不变式，那么我们可能拥有一个设计不良的类或一个纯数据结构。

接受参数的构造函数因所服务的类而异。其余操作则具有更规律的模式。

我们如何知道一个类是否需要默认构造函数？如果我们希望在不指定初始化器的情况下创建类的对象，则需要默认构造函数。最常见的例子是当我们想要将类的对象放入标准库 vector 中时。以下代码之所以能工作，仅仅是因为我们为 int、string 和 vector<int> 提供了默认值：

```
vector<double> vd(10);        // vector of 10 doubles, each initialized to 0.0
vector<string> vs(10);        // vector of 10 strings, each initialized to ""
vector<vector<int>> vvi(10);  // vector of 10 vectors, each initialized to vector<>()
```

因此，拥有默认构造函数通常很有用。问题变成了：“什么时候有默认构造函数是有意义的？” 一个答案是：“当我们可以用有意义且明显的默认值为类建立不变式时。” 对于每种类型 T，如果存在默认值，T() 就是默认值。例如，double() 是 0.0，string() 是 ""，vector<int>() 是空的 int vector，在 §8.4.2 中我们将 Date() 设为 2001 年 1 月 1 日。对于我们的 Vector，这将是：

```
class Vector {
public:
    Vector() : sz{0}, elem{nullptr} {}
    // ...
};
```

如果类获取了资源，则需要析构函数。资源是你“从某处获取”并在使用完毕后必须归还的东西。明显的例子是你从自由存储区（使用 new）获取并必须归还给自由存储区（使用 delete 或 delete[]）的内存。我们的 Vector 获取内存来保存其元素，因此必须归还该内存；因此，它需要析构函数。随着程序变得更加雄心勃勃和复杂，你可能会遇到的其他资源包括文件（如果打开一个，也必须关闭它）、锁、线程句柄和套接字（用于与进程和远程计算机通信）。

类需要析构函数的另一个迹象是它拥有指针或引用成员。如果类有指针或引用成员，它通常需要析构函数和复制操作。

需要析构函数的类几乎总是也需要复制和/或移动操作（构造函数和赋值）。原因是，如果对象已获取资源（并且有一个指向它的指针成员），则复制的默认含义（浅拷贝，逐成员复制）几乎肯定是错误的。再次，vector 是经典示例。

此外，派生类可能具有析构函数的基类需要虚析构函数（§15.5.2）。

如果类需要任何一个必要操作，它可能需要所有操作。这总结为两条流行的经验法则：

- 零规则：如果不需要，不要定义任何必要操作。
- 全规则：如果需要定义任何必要操作，请定义所有操作。

那条第二条规则通常被称为“三法则”或“五法则”，因为人们对如何计算操作不一致（例如，你是将赋值和构造算作一还是两个？const 和非 const 版本呢？）

例如，这样的类不需要显式定义必要操作，因为编译器会从 string 和 vector 提供的操作中正确生成它们：

```
struct Club {
 string name;
 vector<Member> members;
 };
```

### 17.5.1 显式构造函数

接受单个参数的构造函数定义了从其参数类型到其类的转换。这可能非常有用。例如：

```
class complex {
 public:
 complex(double); // defines double-to-complex conversion
 complex(double,double);
 ...
 };
```

```
complex z1 = 3.14; // OK: convert 3.14 to (3.14,0)
 complex z2 = complex{1,2, 3,4};
```

但是，隐式转换应谨慎且适度地使用，因为它们可能导致意外且不希望的效果。例如，目前为止定义的我们的 Vector 有一个接受 int 的构造函数。这意味着它定义了从 int 到 Vector 的转换。例如：

```
class Vector {
 ...
 Vector(int);
 ...
 };
```

```
Vector v = 10; // odd: makes a Vector of 10 doubles
 v = 20; // eh? Assigns a new Vector of 20 doubles to v
```

```
void f(const Vector&);
 f(10); // eh? Calls f with a new Vector of 10 doubles
```

似乎我们得到了比预期更多的东西。幸运的是，抑制将构造函数用作隐式转换的用法很简单。显式构造函数仅提供通常的构造语义，而不提供隐式转换。例如：

