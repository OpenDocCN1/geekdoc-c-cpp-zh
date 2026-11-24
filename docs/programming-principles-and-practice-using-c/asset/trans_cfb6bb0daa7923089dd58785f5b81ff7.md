

库不应该泄漏内存，因为有人可能将其作为不应泄漏内存的系统的一部分来使用。一般来说，不泄漏内存本身就是个好主意。许多程序员将内存泄漏视为粗心大意的证据。不过，这有点过分了。当你在操作系统（Unix、Windows 等等）下运行程序时，程序结束时所有内存都会自动返回给系统。因此，如果你知道你的程序不会使用超过可用内存的空间，你完全可以合理地决定“泄漏”内存，直到操作系统为你完成释放。但是，如果你决定这样做，请务必确保你的内存消耗估计是正确的，否则人们就有充分的理由认为你粗心大意。

## 17.5 Destructors

现在我们知道如何为 vector 存储元素了。我们只需在自由存储区为元素分配足够的空间，并通过指针访问它们：

```
// a very simplified vector of doubles
class vector {
    int sz;     // the size
    double* elem; // a pointer to the elements
public:
    vector(int s)     // constructor
    :sz(s),        // initialize sz
      elem(new double[s])   // initialize elem
    {
        for (int i=0; i<s; ++i) elem[i]=0; // initialize elements
    }
    int size() const { return sz; } // the current size
    // ...
};
```

因此，sz 是元素的数量。我们在构造函数中对其进行初始化，vector 的用户可以通过调用 size() 获取元素的数量。元素的空间在构造函数中使用 new 分配，从自由存储区返回的指针存储在成员指针 elem 中。

请注意，我们将元素初始化为默认值（0.0）。标准库 vector 也是如此，因此我们认为从一开始就最好也这样做。

不幸的是，我们最初的原始 vector 会泄漏内存。在构造函数中，它使用 new 为元素分配内存。为了遵循 §17.4 中所述的规则，我们必须确保使用 delete 释放这块内存。请看：

```
void f(int n)
{
    vector v(n); // allocate n doubles
    // ...
}
```

当我们离开 f() 时，v 在自由存储区上创建的元素不会被释放。我们可以为 vector 定义一个 clean_up() 操作并调用它：

```
void f2(int n)
{
    vector v(n); // define a vector (which allocates another n ints)
    // ... use v ...
    v.clean_up(); // clean_up() deletes elem
}
```

这行得通。然而，自由存储区最常见的问题之一是人们忘记 delete。clean_up() 也会出现同样的问题；人们会忘记调用它。我们可以做得更好。基本思路是让编译器了解一个与构造函数功能相反的函数，就像它了解构造函数一样。这种函数必然被称为析构函数。就像在创建类对象时会隐式调用构造函数一样，当对象超出作用域时，也会隐式调用析构函数。构造函数确保对象被正确创建和初始化。相反，析构函数确保对象在销毁前被正确清理。例如：

```
// a very simplified vector of doubles
class vector {
    int sz; // the size
    double* elem; // a pointer to the elements
    public:
    vector(int s) // constructor
    :sz(s), elem(new double[s]) // allocate memory
    {
        for (int i=0; i<s; ++i) elem[i]=0; // initialize elements
    }
    ~vector() // destructor
    { delete[] elem; } // free memory
    // ...
};
```

鉴于此，我们可以编写：

```
void f3(int n)
{
    int* p = new int[n];    //allocate n ints
    vector v(n);            // define a vector (which allocates another n ints)
    // ... use p and v ...
    delete[] p;             // deallocate the ints
} // vector automatically cleans up after v
```

突然间，那个 delete[] 看起来既繁琐又容易出错！有了 vector，就没有理由在函数结束时使用 new 分配内存，只是为了用 delete[] 释放它。vector 正是这么做的，而且做得更好。特别是，vector 不会忘记调用其析构函数来释放元素所用的内存。

我们在这里不会详细讨论析构函数的用途，但它们非常适合处理需要先获取（从某处）然后再归还的资源：文件、线程、锁等。还记得 iostreams 如何清理自身吗？它们会刷新缓冲区、关闭文件、释放缓冲区空间等。这都是由它们的析构函数完成的。每个“拥有”资源的类都需要一个析构函数。

### 17.5.1 Generated destructors

如果类的成员具有析构函数，那么当包含该成员的对象被销毁时，该析构函数会被调用。例如：

```
struct Customer {
    string name;
    vector<string> addresses;
    // ...
};

void some_fct()
{
    Customer fred;    // initialize fred
    // use fred
}
```

当我们退出 some_fct()，使 fred 超出作用域时，fred 会被销毁；也就是说，name 和 addresses 的析构函数会被调用。这显然是析构函数有用所必需的，有时表述为“编译器为 Customer 生成了一个析构函数，它会调用成员的析构函数。”这确实通常是实现析构函数会被调用这一显而易见且必要的保证的方式。

成员（以及基类）的析构函数会从派生类析构函数（无论是用户定义的还是生成的）中隐式调用。基本上，所有规则归结为：“对象被销毁时会调用析构函数”（通过超出作用域、通过 delete 等）。

### 17.5.2 Destructors and free store

析构函数在概念上很简单，但是许多最有效的 C++ 编程技术的基础。基本思路很简单：

- 类对象为正常运作所需的任何资源，都在构造函数中获取。
- 在对象的生命周期内，它可以释放资源并获取新资源。
- 在对象生命周期结束时，析构函数释放对象仍拥有的所有资源。

处理 vector 自由存储区内存的匹配构造函数/析构函数对是典型示例。我们将在 §19.5 中以更多示例回到这个想法。在这里，我们将考察一个重要的应用，它来自自由存储区和类层次结构的结合使用。请看：

```
Shape* fct()
{
    Text tt(Point(200,200),"Annemarie");
    // ...
    Shape* p = new Text(Point(100,100),"Nicholas");
    return p;
}

void f()
{
    Shape* q = fct();
    // ...
    delete q;
}
```

这看起来相当合理——确实如此。一切都能正常工作，但让我们看看是如何工作的，因为这揭示了一种优雅、重要、简单的技术。在 fct() 内部，Text 对象 tt 在退出 fct() 时会被正确销毁。Text 有一个 string 成员，显然需要调用其析构函数——string 处理内存获取和释放的方式与 vector 完全相同。对于 tt，这很简单：编译器就像 §17.5.1 中描述的那样，直接调用 Text 的生成析构函数。但是，从 fct() 返回的那个 Text 对象呢？调用函数 f() 完全不知道 q 指向一个 Text；它只知道它指向一个 Shape。那么 delete p 如何调用 Text 的析构函数呢？

在 §14.2.1 中，我们略过了 Shape 有析构函数这一事实。实际上，Shape 有一个虚析构函数。这就是关键。当我们说 delete p 时，delete 会查看 p 的类型以判断是否需要调用析构函数，如果需要，就会调用它。因此，delete p 调用 Shape 的析构函数 ~Shape()。但是 ~Shape() 是虚函数，因此——使用虚函数调用机制（§14.3.1）——该调用会调用 Shape 派生类的析构函数，在这里就是 ~Text()。如果 Shape::~Shape() 不是虚函数，Text::~Text() 就不会被调用，Text 的 string 成员也就不会被正确销毁。

经验法则：如果一个类有虚函数，它就需要一个虚析构函数。原因是：

1. 如果一个类有虚函数，它很可能被用作基类，并且
2. 如果它是基类，其派生类很可能使用 new 分配，并且
3. 如果派生类对象使用 new 分配并通过指向其基类的指针操作，那么
4. 它很可能通过指向其基类的指针被删除

请注意，析构函数是通过 delete 隐式或间接调用的。它们不会被直接调用。这省去了很多棘手的工作。

### TRY THIS

编写一个小程序，使用基类和成员，在构造函数和析构函数被调用时输出一行信息。然后，创建一些对象，观察它们的构造函数和析构函数是如何被调用的。

## 17.6 Access to elements

为了使 vector 可用，我们需要一种读写元素的方法。首先，我们可以提供简单的 get() 和 set() 成员函数：

```cpp
// a very simplified vector of doubles
class vector {
    int sz; // the size
    double* elem; // a pointer to the elements
public:
    vector(int s) :sz(s), elem(new double[s]) { // constructor
    ~vector() { delete[] elem; } // destructor
```

