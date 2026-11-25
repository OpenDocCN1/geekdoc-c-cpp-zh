

## this 指针

每个类成员函数都有一个隐藏参数：this 指针。this 指向单个对象。因此，在每次调用 GetAge() 或 SetAge() 时，该对象的 this 指针都作为隐藏参数包含在内。

this 指针的作用是指向被调用函数的那个单个对象。通常，你不需要 this；你只需调用函数并设置成员变量。不过，偶尔你需要访问对象本身（也许是为了返回指向当前对象的指针）。正是在这个时候，this 指针才变得非常有用。

通常，你不需要在对象的函数内部使用 this 指针来访问该对象的成员变量。不过，如果你愿意，可以显式调用 this 指针。清单 11.4 中的程序说明了如何使用 this 指针。

```cpp
LISTING 11.4 The Full Text of This.cpp
1: #include <iostream>
2:
3: class Rectangle
4: {
5: public:
6:   Rectangle();
7:   ~Rectangle();
8:   void SetLength(int length) { this->itsLength = length; }
9:   int GetLength() const { return this->itsLength; }
10: void SetWidth(int width) { itsWidth = width; }
11: int GetWidth() const { return itsWidth; }
12:
13: private:
14:   int itsLength;
15:   int itsWidth;
16: };
17:
18: Rectangle::Rectangle()
19: {
20:   itsWidth = 5;
21:   itsLength = 10;
22: }
23:
24: Rectangle::~Rectangle()
25: {
26: }
27:
28: int main()
29: {
30:   Rectangle theRect;
31:   std::cout << "theRect is " << theRect.GetLength()
32:   << " feet long.\n";
33:   std::cout << "theRect is " << theRect.GetWidth()
34:   << " feet wide.\n";
35:
36:   theRect.SetLength(20);
37:   theRect.SetWidth(10);
38:
39:   std::cout << "theRect.Length is " << theRect.GetLength()
40:       << " feet long\n";
41:   std::cout << "theRect.Width is " << theRect.GetWidth()
42:       << " feet wide.\n";
43:
44:   return 0;
45: }
```

运行程序时，将显示以下内容：

```
theRect is 10 feet long
theRect is 5 feet wide
theRect is 20 feet long
theRect is 10 feet wide
```

SetLength() 和 GetLength() 访问函数显式使用 this 指针来访问 Rectangle 对象的成员变量。SetWidth 和 GetWidth 访问函数则不使用。它们的行为没有区别，尽管不带 this 指针的函数可能更易读。

> 如果 this 指针仅仅如此，那么跟你提起它也就没什么意义了。但因为 this 是一个指针，它存储对象的内存地址，可以成为一个强大的工具。
>
> 你将在本书后面看到 this 指针的实际用途，届时将在第 15 小时“使用运算符重载”中讨论运算符重载。
>
> 你不必担心创建或删除 this 指针。编译器会处理这些事项。

## 悬空或野指针

一种难以查找且棘手的错误来源是野指针。当你对指针调用 delete（从而释放它所指向的内存），然后在没有重新赋值的情况下再次尝试使用该指针时，就会产生野指针。

这就像 Acme 邮购公司搬走了，你却仍然按下电话上的快速拨号按钮。可能什么糟糕的事都不会发生——一部电话在废弃的仓库里响起。另一种可能是，该电话号码已重新分配给一名夜班工人，而你刚刚把他们吵醒了！

小心在对指针调用 delete 后再使用它。该指针仍然指向旧的内存区域，但编译器可以自由地在那里放置其他数据。使用该指针可能导致程序崩溃。更糟糕的是，你的程序可能会一路顺畅地运行，几分钟后才崩溃。这被称为定时炸弹，绝非乐事。为了安全起见，在删除指针后，将其设置为 NULL。这可以“解除”指针的武装。

> 此类指针通常也被称为野指针或悬空指针。

## const 指针

你可以在类型之前、类型之后或两处同时使用关键字 const 来修饰指针。例如，以下所有声明都是合法的：

```
const int *pOne;
int * const pTwo;
const int * const pThree;
```

这三条语句的含义并不完全相同。pOne 是指向常量整数的指针。通过该指针无法更改所指向的值。这意味着你不能写以下内容：

```
*pOne = 5;
```

如果尝试这样做，编译器会报错。

pTwo 是指向整数的常量指针。整数可以更改，但 pTwo 不能指向其他任何东西。常量指针不能重新赋值。这意味着你不能写以下内容：

```
pTwo = &x;
```

pThree 是指向常量整数的常量指针。所指向的值不能更改，且 pThree 不能更改为指向其他任何东西。

在星号右侧画一条想象中的分界线。如果 const 位于线的左侧，则表示对象是常量。如果 const 位于线的右侧，则表示指针本身是常量：

```
const int *p1; // the int pointed to is constant
int * const p2; // p2 is constant, it can't point to anything else
```

## const 指针和 const 成员函数

在第 8 小时“创建基本类”中，你学习过可以将 const 关键字应用于成员函数。当函数声明为 const 时，编译器会将从该函数内部更改对象数据的任何尝试标记为错误。

如果你声明一个指向 const 对象的指针，那么只能使用该指针调用 const 函数。清单 11.5 中的 ConstPointer 程序说明了这一点。

### 清单 11.5 ConstPointer.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: class Rectangle
4: {
5: public:
6:    Rectangle();
7:    ~Rectangle();
8:    void SetLength(int length) { itsLength = length; }
9:
10:    int GetLength() const { return itsLength; }
11:
12:    void SetWidth(int width) { itsWidth = width; }
13:    int GetWidth() const { return itsWidth; }
14:
15: private:
16:    int itsLength;
17:    int itsWidth;
18: };
19:
20: Rectangle::Rectangle() :
21:    itsWidth(5),
22:    itsLength(10)
23: {}
24:
25: Rectangle::~Rectangle()
26: {}
27:
28: int main()
29: {
30:    Rectangle * pRect = new Rectangle;
31:    const Rectangle * pConstRect = new Rectangle;
32:    Rectangle * const pConstPtr = new Rectangle;
33:
34:    std::cout << "pRect width: ";
35:    std::cout << pRect->GetWidth() << " feet\n";
36:    std::cout << "pConstRect width: ";
37:    std::cout << pConstRect->GetWidth() << " feet\n";
38:    std::cout << "pConstPtr width: ";
39:    std::cout << pConstPtr->GetWidth() << " feet\n";
40:
41:    pRect->SetWidth(10);
42:    // pConstRect->SetWidth(10);
43:    pConstPtr->SetWidth(10);
44:
45:    std::cout << "pRect width: ";
46:    std::cout << pRect->GetWidth() << " feet\n";
47:    std::cout << "pConstRect width: ";
48:    std::cout << pConstRect->GetWidth() << " feet\n";
49:    std::cout << "pConstPtr width: ";
50:    std::cout << pConstPtr->GetWidth() << " feet\n";
51:    return 0;
52: }
```

该程序显示以下输出：

```
pRect width: 5 feet
pConstRect width: 5 feet
pConstPtr width: 5 feet
pRect width: 10 feet
pConstRect width: 5 feet
pConstPtr width: 10 feet
```

第 3–17 行声明 Rectangle 类。第 12 行将 GetWidth() 成员函数声明为 const。第 29 行声明一个指向 Rectangle 的指针。第 30 行声明 pConstRect，它是指向常量 Rectangle 的指针。第 31 行声明 pConstPtr，它是指向 Rectangle 的常量指针。

第 33–38 行显示宽度的值。

在第 40 行，pRect 用于将矩形的宽度设置为 10。在第 41 行，本应使用 pConstRect，但它被声明为指向常量 Rectangle。因此，它不能合法地调用非 const 成员函数，并被注释掉了。在第 31 行，pConstPtr 被声明为指向矩形的常量指针。换句话说，指针是常量的，不能指向其他任何东西，但矩形本身不是常量。

> **顺便说一句**
> 当你将对象声明为 const 时，实际上是在声明 this 指针是指向 const 对象的指针。const this 指针只能与 const 成员函数一起使用。
> 常量对象和常量指针将在下一小时再次讨论，届时将讨论对 const 对象的引用。

## 摘要

指针可以指向整数等简单数据类型，也可以指向对象。

对象可以在堆上创建和删除。如果你已声明一个对象，可以声明指向该类的指针，并在堆上实例化该对象。

