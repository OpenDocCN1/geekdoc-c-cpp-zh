

```
31   bool validdata = true;
32
33   if (w <= 0)      // if w is valid
34      width = w;   // copy it to width
35   else
36      validdata = false;  // else leave width unchanged
37
38   return validdata;
39 }
40
```

```
42  ******************************
43  * Rectangle::getlength        *
44  *                           *
45  * This function returns the value in member variable length. *
46  *                           *
47  ******************************
48  double Rectangle::getlength()
49  {
50     return length;
```

```
52  ******************************
53  * Rectangle::getwidth         *
54  *                           *
55  * This function returns the value in member variable width. *
56  *                           *
57  ******************************
58  double Rectangle::getwidth()
59  {
60     return width;
```

```
62  ******************************
63  * Rectangle::getArea          *
64  *                           *
65  * This function calculates and returns the area of the rectangle. *
66  *                           *
67  ******************************
68  double Rectangle::getArea()
69  {
70     return length * width;
```

查看五个函数的代码。请注意，访问器函数 getlength、getWidth 和 getArea 与程序 7-3 中出现的相同。但是，对两个修改器函数 setlength 和 setwidth 进行了更改，以说明公共类函数保护私有成员数据的另一种方式。在程序 7-3 中，如果传递给它们无效数据，setlength 和 setWidth 函数会为 length 和 width 使用默认值。在 Rectangle 类代码中，这两个函数返回一个布尔值，指示接收到的值是否存储在成员变量中。如果接收到有效参数，则将其存储在成员变量中并返回 true。如果接收到无效参数，则成员变量保持不变并返回 false。使用此类的客户端程序必须测试返回的布尔值以确定如何继续。

现在看第 2 行，它包含以下 #include 指令：

```
#include "Rectangle.h"
```

此指令包含 Rectangle.h 文件，该文件包含 Rectangle 类声明。请注意，头文件名用双引号字符（" "）括起来，而不是尖括号（< >）。当包含 C++ 系统头文件（例如 iostream）时，将文件名用尖括号括起来。当包含位于编译器的包含文件目录中的自有文件时。即存放所有标准 C++ 头文件的目录或文件夹。当包含你自己编写的头文件（例如类规范文件）时，将文件名用双引号括起来。这表明该文件位于当前项目目录中。

任何使用 Rectangle 类的文件都必须为 Rectangle.h 文件包含 #include 指令。我们需要在类规范文件中包含 Rectangle.h，因为该文件中的函数属于 Rectangle 类。在编译器可以处理名称中带有 Rectangle:: 的函数之前，必须已经处理了 Rectangle 类声明。

将 Rectangle 类存储在其自己的规范文件和实现文件中后，我们可以看到如何在程序中使用它们。程序 7-12 是程序 7-4 的修改版本。请注意，程序 7-12 比程序 7-3 短得多，因为它不包含矩形类声明或成员函数定义。相反，它旨在与类规范文件和实现文件一起编译和链接。程序 7-12 只需包含创建和使用矩形对象的代码。

### 程序 7-12

```
// This program uses the Rectangle class.
#include <iostream>
#include "Rectangle.h"    // Needed for Rectangle class
using namespace std;

// Function prototype
void getData(Rectangle &);

int main()
{
    Rectangle box;    // Define a Rectangle object

    // Get the length and width.
    cout << "This program will calculate the area of a\n";
    cout << "rectangle.\n";
    getData(box);    // Get the length and width

    // Display the data.
    cout << "Here is the rectangle's data:\n";
    cout << "Length: " << box.getLength() << endl;
    cout << "Width: " << box.getWidth() << endl;
    cout << "Area: " << box.getArea() << endl;
    return 0;
}

//**************************************************************
// Definition of function getData.                              *
// Uses a reference parameter to get box dimensions.            *
//**************************************************************
void getData(Rectangle &box)
{
    double temp;    // To hold the length
    cout << "Enter the length of the rectangle: ";
    cin >> temp;    // Get the length
    box.setLength(temp);    // Store in box object

    cout << "Enter the width of the rectangle: ";
    cin >> temp;    // Get the width
    box.setWidth(temp);    // Store in box object
}
```

请注意，程序 7-12 的第 6 行包含 Rectangle.h 文件的 #include 指令。这是必需的，以便将 Rectangle 类声明包含在文件中。

现在我们已经为该程序创建了三个文件，必须执行以下步骤才能创建可执行程序。

首先，应编译实现文件 Rectangle.cpp 以创建目标文件。该文件通常命名为 Rectangle.o。

接下来，必须编译位于文件 rect7-12.cpp 中的主程序文件以创建目标文件。该文件通常命名为 rect7-12.obj。最后，将目标文件 rect7-12.obj 和 rectangle.obj 链接在一起以创建可执行文件，该文件通常命名为类似 rect7-12.exe 的文件。

### 表 7-1 程序 7-12 使用的文件

| 文件 | 描述 |
| :--- | :--- |
| rectangle.h | 包含矩形类声明。该文件由 rectangle.cpp 和 rect7-12.cpp 包含。 |
| rectangle.cpp | 包含矩形类成员函数的定义。编译该文件以创建目标文件，例如 rectangle.obj。 |
| rect7-12.cpp | 包含 main 函数和该类中的任何其他函数。在此示例中，应用程序仅包含 main() 函数。编译该文件以创建目标文件，例如 rect7-12.obj。 |
| 链接 .obj 文件 | 通过编译 rectangle.cpp 和 rect7-12.cpp 创建的两个目标代码文件被链接以生成可执行文件 rect7-12.exe。 |

### 图 7-6

![](img/c9f24889fd2f47832bbfd58a740f2229_710_0.png)

这些步骤的具体细节因每个 C++ 开发系统而异。

幸运的是，大多数系统会自动为你执行所有这些步骤。例如，在 Microsoft Visual C++ 中，你创建一个项目，然后将所有文件添加到项目中。编译项目时，会为你处理这些步骤并生成可执行文件。创建可执行文件后，你可以运行程序。当为 `example3` 和 `base3` 输入有效输出时，显示的输出应与程序 7.3 所示的输出相同。

![](img/c9f24889fd2f47832bbfd58a740f2229_711_0.png)

注意：附录 J“多源文件程序”位于学生光盘中，提供了有关创建多文件项目的其他信息。

## 使用多个文件的优势

将客户端程序与其使用的类的细节分开被认为是良好的编程实践。类是抽象数据类型的一个示例，这意味着类的用户只需考虑如何编写使用该类的应用程序、它可以保存什么类型的数据、它提供哪些函数以及如何调用它们。换句话说，类的用户不需要知道类的实现的任何内容。此外，通常许多不同的程序使用特定的类。如果定义类成员函数的实现代码在其自己的单独文件中，则该代码不必出现在使用该类的所有程序中。它只需要包含定义的文件即可。

将类分为规范文件和实现文件也被认为是良好的

