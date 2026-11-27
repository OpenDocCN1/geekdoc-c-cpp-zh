
## 将 const 与访问器一起使用

请注意，关键字 const 出现在 getWidth、getLength 和 getArea 成员函数的头部，如下所示：

```
double Rectangle::getWidth() const
double Rectangle::getLength() const
double Rectangle::getArea() const
```

请回顾，这些函数在类中也使用了 const 关键字进行了声明。当将成员函数标记为 const 时，const 关键字必须同时出现在声明和函数头部中。

从本质上讲，当将成员函数标记为 const 时，你是在告诉编译器调用对象是一个常量。如果你在函数中不小心编写了更改调用对象数据的代码，编译器会生成错误。因为这减少了代码中出现错误的几率，因此将所有访问器函数标记为 const 是一种良好的做法。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_742_0.png)

## 定义类的实例

概念：类对象必须在类声明之后定义。

与结构体变量一样，类对象在被定义之前不会在内存中创建。这是因为单独的类声明并不会创建对象，而只是对对象的描述。我们可以使用它来创建一个或多个对象，这些对象是类的实例。

类对象使用简单的定义语句创建，就像变量一样。以下是简单对象定义语句的一般格式：

```
ClassName objectName;
```

在一般格式中，ClassName 是类的名称，objectName 是我们给对象起的名称。

例如，以下语句将 box 定义为 Rectangle 类的一个对象：

```
Rectangle box;
```

定义类对象称为类的实例化。在此语句中，box 是 Rectangle 类的一个实例。

## 访问对象的成员

我们之前定义的 box 对象是 Rectangle 类的一个实例。假设我们想要更改 box 对象中 width 变量的值。为此，我们必须使用 box 对象来调用 setWidth 成员函数，如下所示：

```
box.setWidth(12.7);
```

就像你使用点运算符来访问结构体的成员一样，你也使用点运算符来调用类的成员函数。此语句使用 box 对象来调用 setWidth 成员函数，并将 12.7 作为参数传递。结果，box 对象的 width 变量将被设置为 12.7。以下是使用 box 对象调用成员函数的其他语句示例：

```
box.setLength(4.8); // Set box's length to 4.8.
x = box.getWidth(); // Assign box's width to x.
cout << box.getLength(); // Display box's length.
cout << box.getArea(); // Display box's area.
```

> 注意：请注意，在 Rectangle 类的成员函数内部，不使用点运算符来访问类的任何成员变量。当使用对象来调用成员函数时，成员函数可以直接访问该对象的成员变量。

## 类演示程序

程序 13-1 是一个演示 Rectangle 类的完整程序。

### 程序 13-1

```
// This program demonstrates a simple class.
#include <iostream>
using namespace std;

// Rectangle class declaration.
class Rectangle
{
   private:
      double width;
      double length;

   public:
      void setWidth(double);
      void setLength(double);
      double getWidth() const;
      double getLength() const;
      double getArea() const;
};

//****************************************************************
// setWidth assigns a value to the width member. *
//****************************************************************

void Rectangle::setWidth(double w)
{
   width = w;
}

//****************************************************************
// setLength assigns a value to the length member. *
//****************************************************************
void Rectangle::setLength(double len)
{
    length = len;
}
//***********************************************************
// getWidth returns the value in the width member. *
//***********************************************************
double Rectangle::getWidth() const
{
    return width;
}
//***********************************************************
// getLength returns the value in the length member. *
//***********************************************************
double Rectangle::getLength() const
{
    return length;
}
//***********************************************************
// getArea returns the product of width times length. *
//***********************************************************
double Rectangle::getArea() const
{
    return width * length;
}
//***********************************************************
// Function main *
//***********************************************************

int main()
{
    Rectangle box; // Define an instance of the Rectangle class
    double rectWidth; // Local variable for width
    double rectLength; // Local variable for length

    // Get the rectangle's width and length from the user.
    cout << "This program will calculate the area of a\n";
    cout << "rectangle. What is the width? ";
    cin >> rectWidth;
    cout << "What is the length? ";
    cin >> rectLength;

    // Store the width and length of the rectangle
    // in the box object.
    box.setWidth(rectWidth);
    box.setLength(rectLength);
```

### 程序 13-1（续）

```
85 // Display the rectangle's data.
86 cout << "Here is the rectangle's data.\n";
87 cout << "Width: " << box.getWidth() << endl;
88 cout << "Length: " << box.getLength() << endl;
89 cout << "Area: " << box.getArea() << endl;
90 return 0;
91 }
92 }
```

### 程序输出，示例输入以粗体显示

```
This program will calculate the area of a
rectangle. What is the width? 10 [Enter]
What is the length? 5 [Enter]
Here is the rectangle's data:
Width: 10
Length: 5
Area: 50
```

Rectangle 类的声明以及类的成员函数出现在第 6 到 62 行。在 main 函数内部，第 70 行，以下语句创建了一个名为 box 的 Rectangle 对象。

```
Rectangle box;
```

box 对象如图 13-6 所示。请注意，width 和 length 成员变量尚未持有有意义的值。对象的成员变量不会自动初始化为 0。当对象的成员变量首次创建时，它持有变量内存位置中碰巧存在的任何随机值。我们通常将这种随机值称为“垃圾值”。

### 图 13-6

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_745_0.png)

在第 75 到 79 行，程序提示用户输入矩形的宽度和长度。输入的宽度存储在 rectWidth 变量中，输入的长度存储在 rectLength 变量中。在第 83 行，以下语句使用 box 对象来调用 setWidth 成员函数，并将 rectWidth 变量的值作为参数传递：

```
box.setWidth(rectWidth);
```

这将 box 的 width 成员变量设置为 rectWidth 中的值。假设 rectWidth 持有值 10，图 13-7 显示了该语句执行后 box 对象的状态。

### 图 13-7

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_746_0.png)

在第 84 行，以下语句使用 box 对象来调用 setLength 成员函数，并将 rectLength 变量的值作为参数传递。

```
box.setLength(rectLength);
```

这将 box 的 length 成员变量设置为 rectLength 中的值。假设 rectLength 持有值 5，图 13-8 显示了该语句执行后 box 对象的状态。

### 图 13-8

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_746_1.png)

第 88、89 和 90 行使用 box 对象来调用 getWidth、getLength 和 getArea 成员函数，在屏幕上显示它们的返回值。

> 注意：图 13-6 到 13-8 显示了程序执行期间不同时间点 box 对象的状态。对象的状态简单来说就是在任何给定时刻存储在对象属性中的数据。

程序 13-1 只创建了一个 Rectangle 对象。可以创建同一类的许多实例，每个实例都有自己的数据。例如，程序 13-2 创建了三个 Rectangle 对象，名为 kitchen、bedroom 和 den。请注意，清单中省略了第 6 到 62 行，因为它们包含 Rectangle 类的声明和类成员函数的定义。这些行与程序 13-1 中的相同行完全相同。

### 程序 13-2

```
1 // This program creates three instances of the Rectangle class.
2
3 #include <iostream>
4 using namespace std;
5 // Rectangle class declaration.

Lines 6 through 62 have been left out.
```
