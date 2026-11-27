

## 程序 14-13（续）

### 程序输出

```
0 1 2 3 4 5 6 7 8 9
Now attempting to use an invalid subscript.
ERROR: Subscript out of range.
```

## 检查点

myprogramminglab www.myprogramminglab.com

- 14.21 描述重载关系运算符的函数应返回的值。
- 14.22 重载 << 和 >> 运算符有什么优势？
- 14.23 重载的 << 运算符函数应返回什么类型的对象？
- 14.24 重载的 >> 运算符函数应返回什么类型的对象？
- 14.25 如果重载的 << 或 >> 运算符访问类的私有成员，则在该类的声明中必须做什么？
- 14.26 假设类 NumList 已重载 [] 运算符。在下面的表达式中，list1 是 NumList 类的一个实例：
  - list1[25]
  - 将上面的表达式重写为显式调用重载 [] 运算符的函数：

## 14.6 对象转换

概念：可以编写特殊的运算符函数，将类对象转换为任何其他类型。

正如您已经看到的，运算符函数使类能够更像内置数据类型一样工作。运算符函数可以赋予类的另一种功能是自动类型转换。

使用内置数据类型时，数据类型转换会在“幕后”发生。例如，假设程序使用以下变量：

```
int i;
double d;
```

下面的语句会自动将 i 中的值转换为浮点数并将其存储在 d 中：

```
d = i;
```

同样，下面的语句将 d 中的值转换为整数（截断小数部分）并将其存储在 i 中：

```
i = d;
```

同样的功能也可以赋予类对象。例如，假设 distance 是一个 FeetInches 对象，d 是一个 double，如果 FeetInches 写得正确，下面的语句将方便地将 distance 的值转换为浮点数并将其存储在 d 中：

```
d = distance;
```

要能够使用这样的语句，必须编写一个运算符函数来执行转换。学生源代码文件夹 Chapter 14\\FeetInches Version 5 包含带有此类运算符函数的 FeetInches 类版本。以下是将 FeetInches 对象转换为 double 的运算符函数的代码：

```
FeetInches::operator double()
{
   double temp = feet;
   temp += (inches / 12.0);
   return temp;
}
```

此函数包含一个算法，用于计算英尺和英寸测量值的十进制等效值。例如，值 4 英尺 6 英寸将转换为 4.5。该值存储在局部变量 temp 中。然后返回 temp 变量。

> 注意：函数头中未指定返回类型。因为该函数是 FeetInches 到 double 的转换函数，它将始终返回 double。此外，因为该函数不接受参数，所以没有参数。

修订后的 FeetInches 类还有一个将 FeetInches 对象转换为 int 的运算符函数。如下所示的函数只是返回 feet 成员，从而截断英寸值：

```
FeetInches::operator int()
{
   return feet;
}
```

程序 14-14 演示了这两个转换函数。（此文件也存储在学生源代码文件夹 Chapter 14\\FeetInches Version 5 中。）

## 程序 14-14

```
// This program demonstrates the FeetInches class's
// conversion functions.
#include <iostream>
#include "FeetInches.h"
using namespace std;

int main()
{
   double d; // To hold double input
   int i; // To hold int input
```

## 程序 14-14（续）

```
12 // Define a FeetInches object.
13 FeetInches distance;
14
15 // Get a distance from the user.
16 cout << "Enter a distance in feet and inches: \n";
17 cin >> distance;
18
19 // Convert the distance object to a double.
20 d = distance;
21
22 // Convert the distance object to an int.
23 i = distance;
24
25 // Display the values.
26 cout << "The value " << distance;
27 cout << " is equivalent to " << d << " feet\n";
28 cout << "or " << i << " feet, rounded down.\n";
29 return 0;
30 }
```

### 程序输出（示例输入以粗体显示）

请输入英尺和英寸的距离：
英尺：8 [Enter]
英寸：6 [Enter]
值 8 英尺 6 英寸等于 8.5 英尺
或 8 英尺，向下取整。

另请参阅关于创建 String 类的案例研究。您可以从图书配套网站 www.pearsonhighered.com/gaddis 下载该案例研究。

## 检查点

- 14.27 重载二元运算符（如 + 或 -）时，哪个对象被传递给运算符函数的参数？
- 14.28 解释为什么重载的前置和后置 ++ 和 -- 运算符函数应返回一个值。
- 14.29 C++ 如何区分重载的前置和后置 ++ 或 -- 运算符函数？
- 14.30 编写 FeetInches 类的成员函数，重载前置和后置 -- 运算符。在类似于程序 14-14 的简单程序中演示这些函数。

## 14.7 聚合

**概念：** 当一个类包含另一个类的实例时，就会发生聚合。

### 视频笔记

类聚合

在现实生活中，对象经常由其他对象组成。例如，房子由门对象、窗户对象、墙壁对象等组成。正是所有这些对象的组合构成了房子对象。

在设计软件时，有时从其他对象创建对象是有意义的。例如，假设您需要一个对象来表示您在大学修读的课程。您决定创建一个 Course 类，它将保存以下信息：

- 课程名称
- 教师的姓、名和办公室号码
- 教材的标题、作者和出版社

除了课程名称外，该类还将保存与教师和教材相关的项目。您可以将这些项目的属性放在课程类中。但是，一个良好的设计原则是将相关项目分离到它们自己的类中。在此示例中，可以创建一个 Instructor 类来保存与教师相关的数据，并可以创建一个 TextBook 类来保存与教材相关的数据。然后可以将这些类的实例用作 Course 类中的属性。

让我们仔细看看这可能如何实现。为了保持简单，Instructor 类将只有以下函数：

- 一个默认构造函数，将空字符串分配给教师的姓、名和办公室号码。
- 一个接受教师姓、名和办公室号码参数的构造函数
- 一个可用于设置类所有属性的 set 函数
- 一个显示对象属性值的 print 函数

Instructor 类的代码如下所示：

### Instructor.h 的内容

```cpp
1 #ifndef INSTRUCTOR
2 #define INSTRUCTOR
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 // Instructor class
8 class Instructor
9 {
10 private:
11 string lastName; // Last name
12 string firstName; // First name
13 string officeNumber; // Office number
14 public:
15 // The default constructor stores empty strings
// in the string objects.
17      Instructor()
18      {
19          set("", "", "");
20      }
21      // Constructor
22      Instructor(string lname, string fname, string office)
23      {
24          set(lname, fname, office);
25      }
26      // set function
27      void set(string lname, string fname, string office)
28      {
29          lastName = lname;
30          firstName = fname;
31          officeNumber = office;
32      }
33      // print function
34      void print() const
35      {
36          cout << "Last name: " << lastName << endl;
37          cout << "First name: " << firstName << endl;
38          cout << "Office number: " << officeNumber << endl; }
39      #endif
```

接下来显示 TextBook 类的代码。与之前一样，我们希望保持类的简单性。它仅具有默认构造函数、接受参数的构造函数、set 函数和 print 函数。

### TextBook.h 的内容

```cpp
1 #ifndef TEXTBOOK
2 #define TEXTBOOK
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 // TextBook class
8 class TextBook
9 {
10   private:
11   string title; // Book title
12   string author; // Author name
13   string publisher; // Publisher name
14
15   public:
16   // The default constructor stores empty strings
17   // in the string objects.
18   TextBook()
19   { set("", "", ""); }
20
21   // Constructor
22   TextBook(string textTitle, string auth, string pub)
23   { set(textTitle, auth, pub); }
24
25   // set function
26   void set(string textTitle, string auth, string pub)
27   { title = textTitle;
28     author = auth;
29     publisher = pub; }
```

