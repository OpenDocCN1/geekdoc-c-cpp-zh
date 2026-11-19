

- 10.10 如果将检查点 10.9 中高亮代码更改为

`void increment(Count& c, int times)`

输出将是什么？

- 10.11 如果将检查点 10.9 中高亮代码更改为

`void increment(Count& c, int& times)`

输出将是什么？

- 10.12 您可以将检查点 10.9 中高亮代码更改为以下内容吗？

`void increment(const Count& c, int times)`

## 10.4 对象数组

您可以像创建基本值或字符串数组一样创建任何对象的数组。

在第 7 章中，创建了原始类型元素和字符串的数组。您可以创建任何对象的数组。例如，以下语句声明一个包含 10 个 Circle 对象的数组：

```cpp
Circle circleArray[10]; // Declare an array of ten Circle objects
```

数组名为 circleArray，无参构造函数用于初始化数组中的每个元素。因此，circleArray[0].getRadius() 返回 1，因为无参构造函数将 1 赋给 radius。

您还可以使用带参数的构造函数通过数组初始化器来声明和初始化数组。例如，

```cpp
Circle circleArray[3] = {Circle(3), Circle(4), Circle(5)};
```

### 清单 10.5 TotalArea.cpp

```cpp
#include <iostream>
#include <iomanip>
#include "CircleWithPrivateDataFields.h"
using namespace std;

// Add circle areas
double sum(Circle circleArray[], int size)
{
    // Initialize sum
    double sum = 0;

    // Add areas to sum
    for (int i = 0; i < size; i++)
        sum += circleArray[i].getArea();

    return sum;
}

// Print an array of circles and their total area
void printCircleArray(Circle circleArray[], int size)
{
    cout << setw(35) << left << "Radius" << setw(8) << "Area" << endl;
    for (int i = 0; i < size; i++)
    {
        cout << setw(35) << left << circleArray[i].getRadius()
             << setw(8) << circleArray[i].getArea() << endl;
    }

    cout << "---------------------------------------------" << endl;

    // Compute and display the result
    cout << setw(35) << left << "The total area of circles is"
         << setw(8) << sum(circleArray, size) << endl;
}
int main()
{
    const int SIZE = 10;

    // Create a Circle object with radius 1
    Circle circleArray[SIZE]; // create array

    for (int i = 0; i < SIZE; i++)
    {
        circleArray[i].setRadius(i + 1); // new radius
    }

    printCircleArray(circleArray, SIZE); // pass array
    return 0;
}
```

| 半径 | 面积 |
| :--- | :--- |
| 1 | 3.14159 |
| 2 | 12.5664 |
| 3 | 28.2743 |
| 4 | 50.2654 |
| 5 | 78.5397 |
| 6 | 113.097 |
| 7 | 153.938 |
| 8 | 201.062 |
| 9 | 254.469 |
| 10 | 314.159 |
| 圆的总面积是 | 1209.51 |

该程序创建一个包含十个 `Circle` 对象的数组（第 41 行）。第 9 章介绍了两个 `Circle` 类。本示例使用清单 9.9（第 3 行）中定义的 `Circle` 类。数组中的每个对象元素都是使用 `Circle` 类的无参构造函数创建的。在第 43–46 行为每个圆设置新半径。`circleArray[i].setRadius(i + 1)` 在 `Circle` 对象中设置新半径（第 45 行）。数组被传递给 `printCircleArray` 函数，该函数显示每个圆的半径和面积以及圆的总面积（第 48 行）。圆的面积之和使用 `sum` 函数计算（第 33 行），该函数以 `Circle` 对象数组作为参数，并返回一个 `double` 值作为总面积。

- 10.13 如何声明一个包含 10 个字符串对象的数组？

- 10.14 以下代码的输出是什么？

```cpp
int main()
{
   string cities[] = {"Atlanta", "Dallas", "Savannah"};
   cout << cities[0] << endl;
   cout << cities[1] << endl;
   return 0;
}
```

### 静态成员与实例成员

## 10.5 实例成员和静态成员

> 静态变量由类的所有对象共享。静态函数不能访问类的实例成员。

实例数据字段 实例变量

迄今为止在类中使用的数据字段称为实例数据字段，或实例变量。实例变量与类的特定实例相关联；它不在同一类的对象之间共享。例如，假设您使用清单 9.9、CircleWithPrivateDataFields.h 中的 Circle 类创建以下对象：

```cpp
Circle circle1;
Circle circle2(5);
```

circle1 中的半径与 circle2 中的半径独立，并存储在不同的内存位置。对 circle1 半径所做的更改不会影响 circle2 的半径，反之亦然。

静态变量

如果希望类的所有实例共享数据，请使用静态变量，也称为类变量。静态变量在共享内存位置中存储变量的值。因此，如果一个对象更改静态变量的值，则同一类的所有对象都会受到影响。C++ 支持静态函数和静态对象。静态函数可以在不创建类实例的情况下调用。请记住，实例函数只能从特定实例调用。

静态函数 实例函数

让我们通过添加静态变量 numberOfObjects 来修改 Circle 类，以统计创建的 Circle 对象数量。创建该类的第一个对象时，numberOfObjects 为 1。创建第二个对象时，numberOfObjects 变为 2。新圆类的 UML 如图 10.10 所示。Circle 类定义了实例变量 radius 和静态变量 numberOfObjects，实例函数 getRadius、setRadius 和 getArea，以及静态函数 getNumberOfObjects。（请注意，UML 图中静态变量和函数带有下划线。）

UML 表示法：
+ 公共变量或函数
- 私有变量或函数
下划线：静态变量或函数

![](img/ee1edca5e149dc7b6a059a942086b278_410_0.png)

图 10.10 实例变量属于实例，彼此拥有独立的内存存储。静态变量由同一类的所有实例共享。

要声明静态变量或静态函数，请在变量或函数声明中放置修饰符 static。因此，可以按如下方式声明静态变量 numberOfObjects 和静态函数 getNumberOfObjects()：

```cpp
static int numberOfObjects;
static int getNumberOfObjects();
```

新圆类在清单 10.6 中定义。

### 清单 10.6 CircleWithStaticDataFields.h

```cpp
#ifndef CIRCLE_H
#define CIRCLE_H
class Circle
{
public:
    Circle();
    Circle(double);
    double getArea();
    void setRadius(double);
    void setDiameter(double);
    static int getNumberOfObjects();
private:
    double radius;
    static int numberOfObjects;
};
#endif
```

在第 12 行声明了静态函数 getNumberOfObjects，在第 16 行将静态变量 numberOfObjects 声明为类中的私有数据字段。

清单 10.7 给出了 Circle 类的实现：

### 清单 10.7 CircleWithStaticDataFields.cpp

```cpp
#include "CircleWithStaticDataFields.h"
int Circle::numberOfObjects = 0;
// Construct a circle object
Circle::Circle()
{
    radius = 1;
    numberOfObjects++;
}
// Construct a circle object
Circle::Circle(double newRadius)
{
    radius = newRadius;
    numberOfObjects++;
}
// Return the area of this circle
double Circle::getArea()
{
    return radius * radius * 3.14159;
}
// Return the radius of this circle
double Circle::getRadius()
{
return radius;
}
// Set a new radius
void Circle::setRadius(double newRadius)
{
radius = (newRadius >= 0) ? newRadius : 0;
}
// Return the number of circle objects
int Circle::getNumberOfObjects()
{
return numberOfObjects;
}
}
```

静态数据字段 numberOfObjects 在第 3 行初始化。创建 Circle 对象时，numberOfObjects 会递增（第 9、16 行）。实例函数（例如 getArea()）和实例数据字段（例如 radius）属于实例，并且只能在创建实例后使用。它们从特定实例访问。静态函数（例如 getNumberOfObjects()）和静态数据字段（例如 numberOfObjects）可以从类的任何实例访问，也可以从类名访问。

清单 10.8 中的程序演示了如何使用实例变量和静态变量及函数，并说明了使用它们的效果。

### 清单 10.8 TestCircleWithStaticDataFields.cpp

```cpp
#include <iostream>
#include "CircleWithStaticDataFields.h"
using namespace std;

int main()
{
cout << "Number of circle objects created: "
<< Circle::getNumberOfObjects() << endl;

Circle circle1;
cout << "The area of the circle of radius "
<< circle1.getRadius() << " is " << circle1.getArea() << endl;
cout << "Number of circle objects created: "
<< Circle::getNumberOfObjects() << endl;

Circle circle2(5.0);
cout << "The area of the circle of radius "
<< circle2.getRadius() << " is " << circle2.getArea() << endl;
cout << "Number of circle objects created: "
<< Circle::getNumberOfObjects() << endl;

circle1.setRadius(3.3);
cout << "The area of the circle of radius "
<< circle1.getRadius() << " is " << circle1.getArea() << endl;

cout << "circle1.getNumberOfObjects() returns "
<< circle1.getNumberOfObjects() << endl;
}
```

