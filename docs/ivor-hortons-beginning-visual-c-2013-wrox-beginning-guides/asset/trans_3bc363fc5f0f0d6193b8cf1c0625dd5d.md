

使用结构体能够实现的功能，也可以通过使用类来实现。然而，由于在 C++ 广泛使用之前 Windows 是用 C 编写的，结构体在 Windows 编程中随处可见。它至今仍在使用，因此你确实需要了解一些关于结构体的知识。你将先学习结构体，再探索类所提供的更广泛功能。

## 什么是结构体？

到目前为止，你所见到的几乎所有变量都只能存储单一类型的实体——某种数字、一个字符，或同一类型元素的数组。现实世界要复杂一些，几乎任何你能想到的物理对象都需要多个数据项才能对其进行即使是最基本的描述。想想描述一本书这样简单的东西可能需要哪些信息。你可能会考虑书名、作者、出版社、出版日期、页数、价格、主题或分类以及 ISBN 号，仅仅是开头，而且你大概还能不费太多力气想出更多。你可以指定单独的变量来包含描述一本书所需的每个参数，但理想情况下，你会希望有一个单一的数据类型，比如 Book，它涵盖了描述一本书所需的所有内容。我相信你不会惊讶地听到，结构体正好可以为你做到这一点。

## 定义结构体

让我们继续沿用书的概念，假设你只想在书的定义中包含书名、作者、出版社和出版年份。你可以按如下方式定义一个结构体来容纳这些内容：

```
struct Book
{
   char title[80];
   char author[80];
   char publisher[80];
   int year;
};
```

这并不定义任何变量，但它确实定义了一个新类型，该类型的名称是 Book。struct 关键字将 Book 定义为一个结构体，构成该类型对象的元素在花括号内定义。请注意，结构体中定义每个元素的每一行都以分号结束，并且右花括号后面也有一个分号。结构体的元素可以是任何类型，但不能与正在定义的结构体相同。例如，你不能在 Book 的结构体定义中包含一个 Book 类型的元素。你可能认为这是一个限制，但请注意，你可以包含指向 Book* 类型的指针，稍后你将看到这一点。

前面定义中花括号内封闭的元素 title、author、publisher 和 year 被称为 Book 结构体的成员或字段。Book 对象被称为该类型的实例。每个 Book 类型的对象都包含其自己的成员集 title、author、publisher 和 year。你现在可以像创建任何其他类型的变量一样创建 Book 类型的变量：

```
Book novel;   // Declare variable novel of type Book
```

这定义了一个名为 novel 的变量，你现在可以使用它来存储关于一本书的信息。你现在所需要的就是了解如何将数据放入构成 Book 类型变量的成员中。

## 初始化结构体

将数据放入结构体对象成员的第一种方法是在对象定义中为它们定义初始值。假设你想将 novel 初始化为包含你最喜欢的一本书《Paneless Programming》的数据，该书于 1981 年由 Gutter Press 出版。这是一个关于一个人住在冰屋里进行英勇代码开发的故事，正如你可能知道的那样，它启发了著名的好莱坞票房大片《Gone with the Window》。它由 I.C. Fingers 撰写，他也是那部开创性的三卷本著作《The Connoisseur's Guide to the Paper Clip》的作者。有了这些丰富的信息，你可以按如下方式编写 novel 的定义：

```
Book novel
{
    "Paneless Programming",    // Initial value for title
    "I. C. Fingers",           // Initial value for author
    "Gutter Press",            // Initial value for publisher
    1981                       // Initial value for year
};
```

初始值出现在初始化列表中，方式与数组元素非常相似。与数组一样，初始值的顺序需要与结构体定义中成员的顺序相同。novel 结构体的每个成员都分配了相应的初始值，如注释所示。

## 访问结构体的成员

要访问结构体的单个成员，你使用成员选择运算符，即句点；这有时也被称为成员访问运算符。要引用一个成员，你写上结构体变量名，后跟一个句点，再后跟成员名称。要更改 novel 结构体的 year 成员，你可以写：

```
novel.year = 1988;
```

这将 year 成员的值设置为 1988。你可以像使用任何其他变量一样使用结构体的成员。例如，要将成员 year 增加 2，你可以写：

```
novel.year += 2;
```

这增加了 novel 的 year 成员的值。

## 尝试一下：使用结构体

本示例展示了引用结构体成员的工作原理。假设你想编写一个程序来处理你可能在院子里发现的一些东西，例如图 7-1 中专业景观设计的院子所展示的那些东西。

我任意将坐标 0,0 分配给院子的左上角。右下角的坐标是 100,120。因此，第一个坐标值是相对于左上角的水平位置的度量，值从左到右增加，第二个坐标是相同参考点的垂直位置的度量，值从上到下增加。图 7-1 还显示了游泳池和两个小屋相对于院子左上角的位置。因为院子、小屋和游泳池都是矩形的，你可以定义一个结构体类型来表示其中任何一个：

![](img/a15a882028969bf2beb78a417e3d0eec_309_0.png)

图 7-1

```
struct Rectangle
{
    int left;
    int top;        // Top-left point
                    // coordinate pair

    int right;
    int bottom;     // Bottom-right point
                    // coordinate pair
};
```

Rectangle 结构体类型的前两个成员对应矩形左上角点的坐标，接下来的两个对应右下角点的坐标。你可以在表示院子中矩形对象的基本示例中使用此结构：

```
// Ex7_01.cpp
// Exercising structures in the yard
#include <iostream>
using std::cout;
using std::endl;

// Definition of a struct to represent rectangles
struct Rectangle
{
    int left;       // Top-left point
    int top;        // coordinate pair
    int right;
    int bottom;     // Bottom-right point
};

// Prototype of function to calculate the area of a rectangle
long area(const Rectangle& aRect);

// Prototype of a function to move a rectangle
void moveRect(Rectangle& aRect, const int x, const int y);

int main()
{
Rectangle yard { 0, 0, 100, 120 };
Rectangle pool { 30, 40, 70, 80 };
Rectangle hut1, hut2;

hut1.left = 70;
hut1.top = 10;
hut1.right = hut1.left + 25;
hut1.bottom = 30;

hut2 = hut1;        // Define hut2 the same as hut1
moveRect(hut2, 10, 90); // Now move it to the right position

cout << "Coordinates of hut2 are "
     << hut2.left << "," << hut2.top << " and "
     << hut2.right << "," << hut2.bottom << endl;
cout << "The area of the rectangle is " << area(yard) << endl;
cout << "The area of the pool is " << area(pool) << endl;

return 0;
}

// Function to calculate the area of a rectangle
long area(const Rectangle& aRect)
{
return (aRect.right - aRect.left)*(aRect.bottom - aRect.top);
}

// Function to Move a Rectangle
void moveRect(Rectangle& aRect, const int x, const int y)
{
const int length (aRect.right - aRect.left); // Get length of rectangle
const int width (aRect.bottom - aRect.top); // Get width of rectangle

aRect.left = x;        // Set top-left point
aRect.top = y;
aRect.right = x + length; // Get bottom-right point as
aRect.bottom = y + width; // increment from new position
return;
}

