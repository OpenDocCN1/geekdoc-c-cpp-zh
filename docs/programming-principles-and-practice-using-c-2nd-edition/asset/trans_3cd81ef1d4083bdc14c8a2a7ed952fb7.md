

Both get() 和 set() 都使用 elem 指针上的 [] 运算符来访问元素：elem[n].

Now we can make a vector of doubles and use it:

```
vector v(5);
for (int i=0; i<v.size(); ++i) {
    v.set(i,1.1*i);
    cout << "v[" << i << "]==" << v << v.get(i) << "\n";
}
```

这将输出

```
v[0]==0
v[1]==1.1
v[2]==2.2
v[3]==3.3
v[4]==4.4
```

这仍然是一个过于简单的 vector，与通常的下标表示法相比，使用 get() 和 set() 的代码相当丑陋。然而，我们的目标是从小而简单开始，然后逐步扩展我们的程序，并在过程中进行测试。一如既往，这种增长和反复测试的策略可以最大限度地减少错误和调试。

## 17.7 指向类对象的指针

“指针”的概念是通用的，因此我们可以指向几乎可以放入内存的任何东西。例如，我们可以像使用指向 chars 的指针一样使用指向 vectors 的指针：

```
vector* f(int s)
{
    vector* p = new vector(s); // allocate a vector on free store
    // fill *p
    return p;
}
```

```
void f()
{
    vector* q = f(4);
    // use *q
    delete q; // free vector on free store
}
```

请注意，当我们删除一个 vector 时，会调用其析构函数。例如：

```
vector* p = new vector(s);   // allocate a vector on free store
delete p;                    // deallocate
```

### 在自由存储区创建 vector，new 运算符

- 首先为 vector 分配内存
- 然后调用 vector 的构造函数来初始化该 vector；构造函数为 vector 的元素分配内存并初始化这些元素

### 删除 vector，delete 运算符

- 首先调用 vector 的析构函数；该析构函数调用元素的析构函数（如果它们有析构函数），然后释放用于 vector 元素的内存
- 然后释放用于 vector 的内存

请注意它递归工作得多么漂亮（参见 §8.5.8）。使用真正的（标准库）vector，我们还可以执行

```
vector<vector<double>>* p = new vector<vector<double>>(10);
delete p;
```

在这里，delete p 调用 vector<vector<double>> 的析构函数；该析构函数反过来调用其 vector<double> 元素的析构函数，一切几乎都被清理干净，没有留下未销毁的对象，也没有泄漏内存。

因为 delete 调用析构函数（针对诸如 vector 之类具有一个析构函数的类型），delete 通常被认为是销毁对象，而不仅仅是释放它们。

一如既往，请记住，构造函数外的“裸” new 是一个容易忘记删除 new 创建的对象的机会。除非你有一个良好的（即，非常简单的，例如来自 §13.10 和 §E.4 的 Vector ref）删除对象的策略，否则请尝试将 new 放在构造函数中，将 delete 放在析构函数中。

目前为止一切都好，但如果只有一个指针，我们如何访问 vector 的成员？请注意，所有类都支持运算符 .（点）来访问成员，前提是给定对象的名称：

```
vector v(4);
int x = v.size();
double d = v.get(3);
```

同样，所有类都支持运算符 ->（箭头）来访问成员，前提是给定对象的指针：

```
vector* p = new vector(4);
int x = p->size();
double d = p->get(3);
```

与（. 点）一样，->（箭头）可用于数据成员和函数成员。由于内置类型（如 int 和 double）没有成员，-> 不适用于内置类型。点和箭头通常称为成员访问运算符。

## 17.8 搞乱类型：void* 和强制类型转换

使用指针和自由存储区分配的数组，我们非常接近硬件。基本上，我们对指针的操作（初始化、赋值、* 和 []）直接映射到机器指令。在这个级别，语言仅提供一点记号上的便利以及类型系统提供的编译时一致性。偶尔，我们不得不放弃甚至最后一点保护。

自然，我们不想在没有类型系统保护的情况下将就使用，但有时没有逻辑上的替代方案（例如，我们需要与不了解 C++ 类型的另一种语言进行交互）。还有许多不幸的情况，我们需要与未考虑静态类型安全设计的旧代码进行接口。为此，我们需要两样东西：

- 一种指向内存但不知道该内存中驻留何种对象的指针类型
- 一种操作，用于告诉编译器假设（无需证明）由这些指针之一指向的内存是什么类型

类型 "void" 意味着“指向编译器不知道其类型的某些内存的指针”。当我们想要在真正不知道彼此类型的代码片段之间传输地址时，我们使用 void*。示例是回调函数（§16.3.1）的“地址”参数以及内存分配器的最低级别（例如 new 运算符的实现）。

不存在 void 类型的对象，但如前所述，我们使用 void 来表示“无返回值”：

```
void v; // error: there are no objects of type void
void f(); // if returns nothing — f() does not return an object of type void
```

任何对象类型的指针都可以赋值给 void*。例如：

```
void* pv1 = new int; // OK: int* converts to void*
void* pv2 = new double[10]; // OK: double* converts to void*
```

由于编译器不知道 void* 指向什么，我们必须告诉它：

```
void f(void* pv)
{
    void* pv2 = pv;    // copying is OK (copying is what void*s are for)
    double* pd = pv;   // error: cannot convert void* to double*
    *pv = 7;           // error: cannot dereference a void*
                       // error: (we don't know what type of object it points to)
    pv[2] = 9;         // error: cannot subscript a void*
    int* pi = static_cast<int*>(pv); // OK: explicit conversion
    // ...
}
```

static_cast 可用于显式转换相关指针类型，例如 void* 和 double*（§A.5.7）。static_cast 这个名称是为一种丑陋（且危险）的操作故意取的丑陋名称——仅在绝对必要时才使用它。你不应该发现它很有必要——如果有的话。像 static_cast 这样的操作称为显式类型转换（因为它就是这么做的），或者口语上称为强制类型转换（cast，因为它用于支持某些有问题的东西）。

C++ 提供了两种可能比 static_cast 更糟糕的强制类型转换：

- reinterpret_cast 可以在不相关的类型之间进行强制转换，例如 int 和 double*。
- const_cast 可以“去除 const”。

例如：

```
Register* in = reinterpret_cast<Register*>(0xff0);
void f(const Buffer* p)
{
    Buffer* b = const_cast<Buffer*>(p);
    // ...
}
```

第一个示例是 reinterpret_cast 的经典必要且恰当的用法。我们告诉编译器，内存的某个部分（从位置 0xFF 开始的内存）应被视为 Register（大概带有特殊语义）。编写设备驱动程序之类的东西时需要这样的代码。

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_642_0.png)

在第二个示例中，const_cast 从名为 p 的 const Buffer* 中去除了 const。大概，我们知道自己在做什么。

至少 static_cast 不会干扰指针/整数区分或“const 性”，所以如果你觉得需要强制类型转换，请优先使用 static_cast。当你觉得需要强制类型转换时，请重新考虑：有没有不使用强制类型转换编写代码的方法？有没有重新设计该部分程序的方法，使不需要强制类型转换？除非你在与他人的代码或硬件进行接口，否则通常是有方法的。如果没有，请期待微妙且棘手的错误。不要指望使用 reinterpret_cast 的代码具有可移植性。

## 17.9 指针和引用

你可以将引用视为自动解引用的不可变指针，或者视为对象的另一个名称。指针和引用的区别在于：

- 对指针的赋值会更改指针的值（而不是所指向的值）。
- 要获得指针，通常需要使用 &。
- 要访问指针指向的对象，请使用 * 或 []。
- 对引用的赋值会更改所引用对象的值（而不是引用本身）。
- 初始化后，不能让引用引用另一个对象。
- 引用的赋值执行深拷贝（赋值给所引用的对象）；指针的赋值不执行深拷贝（赋值给指针对象本身）。
- 谨防空指针。

例如：

```
int x = 10;
int* p = &x;    // you need & to get a pointer
*p = 7;         // use * to assign to x through p
int* x2 = *p;   // read x through p
int* p2 = &x2;  // get a pointer to another int
p2 = p;         // p2 and p both point to x
p = &x2;        // make p point to another object
```

引用的相应示例是

```
int y = 10;
int& r = y;     // the & is in the type, not in the initializer
r = 7;          // assign to y through r (no * needed!)
int y2 = r;     // read y through r (no * needed!)
```

