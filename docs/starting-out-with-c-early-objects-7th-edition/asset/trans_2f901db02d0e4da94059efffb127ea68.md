

访问器（accessor），或 get 函数。通常将访问器命名为 get 加上要获取其值的成员变量名。函数 getlength 返回存储在 length 成员变量中的值，而 getwidth 返回存储在 width 成员变量中的值。成员函数 getarea 的名称也以 get 开头，因为它计算并返回面积，尽管它并不是获取一个值，而是从成员变量中检索它。

## 程序 7-3

```cpp
// This program implements a Rectangle class.
#include <iostream>
using namespace std;

// Rectangle class declaration
class Rectangle
{
   private:
      double length;
      double width;
   public:
      void setLength(double);
      void setWidth(double);
      double getLength() const;
      double getWidth() const;
      double getArea() const;
};

// Member function implementation section
*****************************************************************
* This function sets the value of the member variable length. *
* If the argument passed to the function is zero or greater,  *
* it is copied into length. If it is negative, 0 is assigned to length.*
*****************************************************************/
void Rectangle::setLength(double len)
{
    if (len >= 0)
        length = len;
    else
    {
        length = 1.0;
        cout << "Invalid length. Using a default value of 1.0\n";
    }
}
//*****************************************************************
* setWidth function *
* This function sets the value of the member variable width. *
* If the argument passed to the function is zero or greater, it is *
* copied into width. If it is negative, 1.0 is assigned to width. *
*****************************************************************/
void Rectangle::setWidth(double w)
{
    if (w >= 0)
        width = w;
    else
    {
        width = 1.0;
        cout << "Invalid width. Using a default value of 1.0\n";
    }
}

53 /* Rectangle::getLength
54 *
55 * This function returns the value in member variable length. *
56 *
57 double Rectangle::getLength()
58 {
59 return length;
60 }
61
62 /* Rectangle::getWidth
63 *
64 * This function returns the value in member variable width. *
65 *
66 double Rectangle::getWidth()
67 {
68 return width;
69 }
70
71 /* Rectangle::getArea
72 *
73 * This function calculates and returns the area of the rectangle. *
74 *
75 double Rectangle::getArea()
76 {
77 return length * width;
78 }
79
80 /* main
81 *
82 int main()
83 {
84 Rectangle box; // declare a Rectangle object
85 double boxLength, boxWidth;

// Get box length and width
cout << "This program will calculate the area of a rectangle.\n";
cout << "What is the rectangle's length? ";
cin >> length;
cout << "What is the width? ";
cin >> width;

// Call member functions to set box dimensions
box.setLength(length);
box.setWidth(width);

// Call member functions to get box information to display
cout << "\nHere is the rectangle's data:\n";
cout << "Length: " << box.getLength() << endl;
cout << "Width: " << box.getWidth() << endl;
cout << "Area: " << box.getArea() << endl << endl;

return 0;
}
```

带有粗体示例输入的程序输出

此程序将计算矩形的面积。
矩形的长度是多少？10 回车
宽度是多少？20 回车

以下是矩形的数据：
长度：10
宽度：20
面积：200

带有不同示例输入的程序输出（以粗体显示）

此程序将计算矩形的面积。
矩形的长度是多少？5 回车
宽度是多少？10 回车

以下是矩形的数据：
长度：5
宽度：10
面积：50

我们之前提到，在设计类时，通常将所有成员变量设为私有，并提供公有的 set 和 get 函数来访问这些变量。这可以保护数据。类外部的函数只能通过调用公有成员函数来访问成员数据，这些函数可以在数据存储到成员变量之前对其进行验证。如果不这样做，数据可能会被损坏，或以可能对类对象行为产生不利影响的方式被修改。请注意在程序 7-3 中，这两个 set 函数是如何编写以过滤无效数据的。它们不允许将无效值存储在成员变量中，而是在传递给它们的数据不可接受时使用默认值。

## 避免状态数据

在 Rectangle 类中，getLength 和 getWidth 成员函数返回存储在 length 和 width 成员变量中的值，但 getArea 成员函数并不返回矩形的面积。你的程序可能会疑惑，为什么矩形的面积也不存储在成员变量中。面积不被存储是因为它可能会变得过时。当一个项目的值依赖于其他数据，而该项目在其他数据更改时不更新时，就说该项目已变得过时。如果矩形的面积存储在成员变量中，那么一旦 length 或 width 成员变量中的任何一个发生更改，其值就会变得不正确。

在设计类时，通常不应使用成员变量来存储可能变得过时的计算值。相反，应提供一个成员函数，使用最新数据计算该值，然后返回计算结果。

## 关于内联函数的更多内容

在设计类时，你需要决定哪些成员函数在类声明中编写为内联函数，哪些在类外部定义。编译器处理内联函数的方式与常规函数完全不同。理解这一差异可能有助于你决定何时使用哪种。

每次调用常规函数时，幕后都会发生很多事情。必须将许多特殊项目（例如函数执行完毕后返回的地址以及函数参数的值）存储在称为栈的内存区域中。此外，会创建局部变量，并保留一个位置来保存函数的返回值。所有这些为函数调用做准备的开销都会占用 CPU 时间。虽然所需时间很小，但如果函数被多次调用（例如在循环中），时间会累积起来。

另一方面，内联函数根本不是以常规意义被调用的。相反，在称为内联展开的过程中，编译器将对函数的每次调用替换为函数本身的实际代码。这意味着，如果函数在程序的多个位置被调用，其完整的代码体将插入到每个调用点。这就是为什么只有代码行数非常少的函数才应编写为内联函数。事实上，如果函数太大，以至于内联展开不切实际，编译器会忽略以这种方式处理函数的请求。但是，当成员函数很小时，使用内联展开可以提高性能，因为它消除了不必进行实际函数调用所带来的开销。

## 检查点

7.1 以下哪项显示了在成员函数定义中正确使用域解析运算符？

- A) fraction::void setDenominator(int)
- B) void fraction::setDenominator(int)

7.2 对象的私有成员变量可以从对象外部通过以下方式访问

- A) 公有成员函数
- B) 任何函数
- C) 点运算符
- D) 域解析运算符

7.3 假设 `scap` 是 Inventory 类的一个实例，以下哪项是对 `setItemNum` 成员函数的有效调用？

- A) `setItemNum(20);`
- B) `scap.setItemNum(20);`
- C) `scap.setItemNum(20);`
- D) `Inventory::setItemNum(20);`

7.4 完成以下代码骨架以声明一个名为 `Date` 的类。该类应包含成员变量和函数，以存储和检索日期的月、日、年组成部分。

```cpp
class Date
{
    // ...
public:
```

## 7.6 构造函数

概念：构造函数是在创建类对象时自动调用的成员函数。

构造函数是一种特殊的公有成员函数，在创建类对象时自动调用以构造该对象。如果类对象不存在，你无法编写提供构造函数的 C++ 语句。你永远看不到它，但每次程序定义对象时，它都会在后台静默运行。然而，程序员在创建类时通常会编写自己的构造函数。如果他们这样做，除了构造类中每个新创建的对象外，它还将

