

int main()
{
   Rectangle theRect;
   std::cout << "theRect is " << theRect.GetLength()
             << " feet long." << std::endl;
   std::cout << "theRect is " << theRect.GetWidth()
             << " feet wide." << std::endl;

   theRect.SetLength(20);
   theRect.SetWidth(10);

   std::cout << "theRect is " << theRect.GetLength()
             << " feet long." << std::endl;
   std::cout << "theRect is " << theRect.GetWidth()
             << " feet wide." << std::endl;

   return 0;
}

运行程序时，将显示以下输出：

```
theRect is 10 feet long.
theRect is 5 feet wide.
theRect is 20 feet long.
theRect is 10 feet wide.
```

第 8-9 行中的 SetLength() 和 GetLength() 访问器函数显式使用 this 指针来访问 Rectangle 对象的成员变量。第 10-11 行中的 SetWidth 和 GetWidth 访问器则不使用。它们的行为没有区别，尽管不使用 this 指针的函数可能更易读。

## NOTE

如果 this 指针仅仅如此，那么费心向你介绍它也就没什么意义了。但由于 this 是一个指针，它存储对象的内存地址，可以成为一个强大的工具。你将在第 15 小时“使用运算符重载”中看到 this 指针的实际用途。你无需担心创建或删除 this 指针。C++ 编译器会处理这些。

## 野指针或悬空指针

难以查找且棘手的 bug 来源之一是野指针。当你对指针调用 delete（从而释放其指向的内存），随后又在未重新赋值的情况下尝试再次使用该指针时，就会产生野指针。这就像你在露营时有人移动了你的帐篷，即使你在 GPS 设备上按下“营地”按钮，也无法到达正确位置。

在对指针调用 delete 后，请注意不要再使用该指针。该指针仍然指向旧的内存区域，但编译器可以在那里放置其他数据；使用该指针可能导致程序崩溃。更糟的是，你的程序可能会一路顺畅地运行，几分钟后才崩溃。这被称为 *定时炸弹*，非常麻烦。为保险起见，在删除指针后，将其设置为 `nullptr`。这可以解除指针的危险。

NOTE 野指针通常也被称为悬空指针或垂悬指针。

## const 指针

你可以在类型之前、类型之后或两者同时使用 const 关键字来修饰指针。例如，以下所有声明都是合法的：

```
const int *pOne;
int * const pTwo;
const int * const pThree;
```

这三条语句的含义并不完全相同。pOne 是指向常量整数的指针。通过该指针无法修改所指向的值。这意味着你不能写出以下代码：

```
*pOne = 5;
```

如果尝试这样做，编译器会报错。

pTwo 是指向整数的常量指针。整数可以被修改，但 pTwo 不能指向其他任何对象。常量指针不能被重新赋值。这意味着你不能写出以下代码：

```
pTwo = 0;
```

pThree 是指向常量整数的常量指针。所指向的值不能被修改，且 pThree 不能被更改为指向其他任何对象。

在星号右侧想象一条线。如果 const 位于线的左侧，表示对象是常量。如果 const 位于线的右侧，表示指针本身是常量：

```
const int *p1; // the int pointed to is constant
int * const p2; // p2 is constant, it can't point to anything else
```

## const 指针和 const 成员函数

在第 8 小时“创建基本类”中，你学习过可以将 const 关键字应用于成员函数。当函数被声明为 const 时，编译器会将从该函数内部更改对象数据的任何尝试标记为错误。

如果你声明一个指向 const 对象的指针，那么只能使用该指针调用 const 函数。清单 11.5 中的 ConstPointer 程序说明了这一点。

## 清单 11.5 ConstPointer.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Rectangle
4: {
5:   public:
6:     Rectangle();
7:    ~Rectangle();
8:     void SetLength(int length) { itsLength = length; }
9:     int GetLength() const { return itsLength; }
10:
11:     void SetWidth(int width) { itsWidth = width; }
12:     int GetWidth() const { return itsWidth; }
13:
14:   private:
15:     int itsLength;
16:     int itsWidth;
17: };
18:
19: Rectangle::Rectangle():
20:   itsWidth(5),
21:   itsLength(10)
22:  {}
23:
24: Rectangle::~Rectangle()
25:  {}
26:
27: int main()
28: {
29:   Rectangle* pRect = new Rectangle;
30:   const Rectangle *pConstRect = new Rectangle;
31:   Rectangle * const pConstPtr = new Rectangle;
32:
33:   std::cout << "pRect width: "
34:            << pRect->GetWidth() << " feet\n";
35:   std::cout << "pConstRect width: "
36:            << pConstRect->GetWidth() << " feet\n";
37:   std::cout << "pConstPtr width: "
38:            << pConstPtr->GetWidth() << " feet\n";
39:
40:   pRect->SetWidth(10);
41:   // pConstRect->SetWidth(10);
42:   pConstPtr->SetWidth(10);
43:
44:   std::cout << "pRect width: "
45:            << pRect->GetWidth() << " feet\n";
46:   std::cout << "pConstRect width: "
47:            << pConstRect->GetWidth() << " feet\n";
48:   std::cout << "pConstPtr width: "
49:            << pConstPtr->GetWidth() << " feet\n";
50:   return 0;
51: }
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

第 3–17 行声明 Rectangle。第 12 行将 GetWidth() 成员函数声明为 const。第 29 行声明一个指向 Rectangle 的指针。第 30 行声明 pConstRect，它是指向常量 Rectangle 的指针。第 31 行声明 pConstPtr，它是指向 Rectangle 的常量指针。

第 33–38 行打印宽度的值。

在第 40 行，pRect 用于将矩形的宽度设置为 10。在第 41 行，本应使用 pConstRect，但它被声明为指向常量 Rectangle。因此，它不能合法地调用非 const 成员函数，并被注释掉了。在第 31 行，pConstPtr 被声明为指向矩形的常量指针。换句话说，指针是常量且不能指向其他任何对象，但矩形不是常量。

> NOTE
> 当你将对象声明为 const 时，实际上是在声明 this 指针是指向 const 对象的指针。const this 指针只能与 const 成员函数一起使用。常量对象和常量指针将在下一小时中再次讨论，届时将讨论对常量对象的引用。

## 总结

可以创建指针来指向整数等简单数据类型，也可以指向对象。

对象可以在堆上创建和删除。如果你已声明一个对象，可以声明指向该类的指针并在堆上实例化该对象。

类的数据成员可以是指向堆上对象的指针。可以在类构造函数或其函数之一中分配内存，并在析构函数中删除内存。

使用指针直接访问计算机内存的能力，是 C++ 程序员可用的最强大的工具之一。

## 问答

问：如果将对象声明为 const 会限制我对它的操作，那我为什么还要这样做？

答：作为程序员，你希望借助编译器来帮助发现 bug。一种难以发现的严重 bug 是函数以调用函数不易察觉的方式更改对象。将对象声明为 const 可以防止此类更改。

问：为什么要费心在堆上声明任何东西？

答：堆上的对象在函数返回后仍然存在。它们也是动态的——你可以为特定应用程序或一组输入数据分配所需数量的对象。此外，在堆上声明的对象可用于创建复杂的数据结构，如第 19 小时“在链表中存储信息”中所探讨的。

问：为什么人们在照片中会有令人毛骨悚然的红眼？

答：这是因为相机的明亮闪光灯反射到人的视网膜上，暴露了滋养眼睛的血管的红色，使瞳孔呈现出恶魔般的外观。

一些相机提供“红眼消除”功能，通过发射两次闪光（一次在拍照之前）来减少这种效果。第一次闪光会导致拍摄对象的瞳孔收缩，从而最大限度地减少红眼效应。

照片中出现白色瞳孔可能是眼病（如视网膜母细胞瘤）的可能指征，这是一种如果早期发现可高度治愈的癌症。如果照片显示白眼效应，拍摄对象应去看眼科医生，以确保其眼睛健康。

## 研讨会

在过去的一小时里，我们深化了你对指针的了解，现在是时候回答几个问题并完成几个练习，以巩固这些知识了。

