
10.10 给出一个正确调用以下函数的示例，以对变量 int num = 7 取负；

```
void makeNegative(int *val)
{
 if (*val > 0)
 *val = -(*val);
}
```

10.11 完成以下程序骨架。完成后，程序应提示用户输入长度（英寸），将该值转换为厘米，并显示结果。你需要编写函数 convert。（注：1 英寸 = 2.54 厘米。不要修改函数 main。）

```
#include <iostream>
#include <iomanip>
using namespace std;

// Write your function prototype here.

int main()
{
 double measurement;

 cout << "Enter a length in inches, and I will convert\n";
 cout << "it to centimeters: ";
 cin >> measurement;
 convert(measurement);
 cout << setprecision(4);
 cout << fixed << showpoint;
 cout << "Value in centimeters: " << measurement << endl;
 return 0;
}

// Write the function convert here.
//
```

10.12 查看以下数组定义：
const int numbers[SIZE] = { 18, 17, 12, 14 };
假设我们想以如下方式将数组传递给函数 processArray：
processArray(numbers, SIZE);
以下哪个函数头是 processArray 函数的正确形式？
- A) void processArray(const int *array, int size)
- B) void processArray(int * const array, int size)

10.13 假设 ip 是指向 int 的指针。编写一条语句，动态分配一个整型变量并将其地址存储在 ip 中，然后编写一条语句释放你刚刚编写的语句所分配的内存。

10.14 假设 ip 是指向 int 的指针。编写一条语句，动态分配一个包含 500 个整数的数组并将其地址存储在 ip 中，然后编写一条语句释放你刚刚编写的语句所分配的内存。

- 10.15 什么是空指针？
- 10.16 给出一个正确返回指针的函数示例。
- 10.17 给出一个错误返回指针的函数示例。

## 10.11 类对象和结构体的指针

CONCEPT: 指针和动态内存分配可用于类对象和结构体。

声明类指针与声明任何其他指针类型相同。例如，如果 Rectangle 定义如下

```
class Rectangle
{
    int width, height;
};
```

你可以按如下方式声明 Rectangle 指针并创建 Rectangle 对象：

```
Rectangle *pRect; // Pointer to Rectangle
Rectangle rect; // Rectangle object
```

并且可以按如下方式将 rect 的地址赋给 pRect：

```
pRect = &rect;
```

现在假设你想通过指针 pRect 访问 Rectangle 对象的成员。因为 *pRect 只是访问 rect 的另一种方式，你可能会认为表达式

```
*pRect.width
```

将访问 rect.width，但事实并非如此。原因是点运算符的优先级高于 * 运算符，因此 *pRect.width 等同于 *(pRect.width)。最后这个表达式是类型错误。要正确使用，必须使用括号强制先应用间接运算符 *，如下所示：

```
(*pRect).width
```

以下语句将正确将矩形的尺寸设置为 10 和 20。

```
(*pRect).width = 10;
(*pRect).height = 20;
```

通过指针访问类对象成员时，括号、间接运算符和点选择器的组合使用可能会导致难以读取的表达式。为解决此问题，C++ 提供了结构指针运算符 ->，用于通过指针访问类对象的成员。它由一个连字符 – 和一个大于号 > 紧挨着书写而成，看起来像一个箭头。使用此运算符，你可以用以下语句设置矩形的尺寸：

```
pRect->width = 10;
pRect->height = 20;
```

类对象的成员函数可以通过指针调用。特别是，如果 ptr 是指向具有成员函数 fun() 的对象的指针，则可以使用以下两个（等价）表达式之一调用该函数：

```
(*ptr).fun();
ptr->fun();
```

### 类对象的动态分配

动态分配的类对象用于构建和管理高级数据结构（如列表（第 17 章学习）和二叉树（第 19 章学习））的程序中。new 运算符用于分配此类对象，其方式与分配其他类型变量相同。例如，以下语句分配一个 Rectangle 对象并设置其尺寸：

```
pRect = new Rectangle;
pRect->width = 10;
pRect->height = 3;
```

如果 Rectangle 有一个接受两个整数参数的构造函数，则可以像这样同时分配对象并调用构造函数：

```
pRect = new Rectangle(10, 30);
```

程序 10-16 说明了这些概念。

### 程序 10-16

```
// This program uses pointers to dynamically allocate
// structures and class objects.
#include <iostream>
#include <string>
using namespace std;
// Person class
class Person
{
private:
string name;
int age;
public:
Person(string name1, int age1)
{
name = name1;
age = age1;
}
int getAge() { return age; }
string getName(){ return name; }
};
// Rectangle structure
struct Rectangle
{
int width, height;
};

int main()
{
    Rectangle *pRect; // Pointer to Rectangle
    Person *pPerson; // Pointer to Person

    // Create a rectangle object and access it through a pointer
    Rectangle rect;
    pRect = &rect;
    (*pRect).height = 12;
    pRect->width = 10;
    cout << "Area of the first rectangle is "
         << pRect->width * pRect->height;

    // Allocate a Rectangle object and access it through a pointer
    pRect = new Rectangle;
    pRect->height = 6;
    pRect->width = 5;
    cout << "Area of the second rectangle is "
         << pRect->width * pRect->height;

    // Allocate a Person object and call its methods through a pointer
    pPerson = new Person("Miguel E. Gonzalez", 23);
    cout << "\n\nThe person's name is " << pPerson->getName();
    cout << "\nThe person's age is " << pPerson->getAge() << endl;

    return 0;
}
```

### 程序输出

第一个矩形的面积是 120
第二个矩形的面积是 30

此人的姓名是 Miguel E. Gonzalez
此人的年龄是 23

### 作为函数参数的类对象指针

结构体和类变量的指针可以作为参数传递给函数。接收指针的函数随后可以使用它来访问或修改结构体的成员。程序 10-17 演示了这一点。

### 程序 10-17

```
// This program illustrates pointers to class objects
// and structures as parameters of functions.

#include <iostream>
#include <string>
using namespace std;

// Person class
class Person
{
private:
string name;
int age;
public:
Person(string name1, int age1)
{
name = name1;
age = age1;
}
int getAge() { return age; }
string getName() { return name; }
};

// Rectangle structure
struct Rectangle
{
int width, height;
};

// Prototypes
void magnify(Rectangle *pRect, int mfactor);
int lengthOfName(Person *p);
void output(Rectangle *pRect);

int main()
{
// Create, then magnify a Rectangle by a factor of 3
Rectangle rect;
rect.width = 4;
rect.height = 2;
cout << "Initial size of rectangle is ";
output(&rect);
magnify(&rect, 3);
cout << "Size of Rectangle after magnification is ";
output(&rect);

// Create a Person and find the length of the person's name
Person *pPerson = new Person("Susan Wu", 32);
cout << "The name " << pPerson->getName()
<< " has length " << lengthOfName(pPerson) << endl;

return 0;
}

//****************************************************************
// Output the dimensions of a rectangle *
//****************************************************************

