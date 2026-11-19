
}
private:
    int m_X, m_Y;
    mutable int m_Count;
};

int main() {
    QTextStream cout(stdout);
    Point p(1,1);
    const Point q(2,2);
    p.set(4,4);
    cout << p.toString() << endl;
    //q.set(4,4);
    return 0;
}
```

- 1 C 版本：__Point_set_int_int (Point* this, int nx, int ny).
- 2 C 版本：__Point_toString_string_const (const Point* this).
- 3 错误：this->m_X = 5，*this 是 const。
- 4 可以，成员是 mutable。
- 5 mutable 可以在 const 方法中更改。
- 6 可以重新赋值 p。
- 7 错误：const 对象不能调用非 const 方法。

在真正的编译器中，set 和 print 的修饰名会被大幅压缩以节省空间，因此对人类读者来说不太容易理解。请注意，**mutable** 成员可以在 const 成员函数中修改，但常规数据成员不能。

你可以将 print() 签名中的 const 视为对不可见 this 参数的修饰符，该参数指向宿主对象。这意味着 print() 函数无法更改 this 所指向的内存。赋值 x = 5; 产生错误的原因是它等同于 this->x = 5;。该赋值违反了 const 规则。

假设你需要处理一个包含未正确使用 const 的类的项目。当你开始为需要它的成员函数、参数和指针添加 const 时，你可能会发现这些更改会引发一连串编译器错误，阻止你构建项目，直到 const 在整个项目中都正确添加为止。当 const 最终被添加到所有正确位置时，你可以说你的类是 **const 正确**。

## 2.14 子对象

对象可以包含另一个对象，在这种情况下，被包含的对象被视为 **子对象**。在示例 2.22 中，每个 `Square` 都有两个 `Point` 子对象。

```
EXAMPLE 2.22 src/subobject/subobject.h

[ . . . ]
class Point {
public:
Point(int xx, int yy) : m_x(xx), m_y(yy) {}
~Point() {
cout << "Point destroyed: ("
<< m_x << ", " << m_y << ")" << endl;
}
private:
int m_x, m_y;
};

class Square {
public:
Square(int ulx, int uly, int lrx, int lry)
: m_UpperLeft(ulx, uly), m_LowerRight(lrx, lry) 1
{}

Square(const Point& ul, const Point& lr) :
m_UpperLeft(ul), m_LowerRight(lr) 2
private:
Point m_UpperLeft, m_LowerRight; 3
};

[ . . . ]
```

- 1 此处需要成员初始化，因为没有默认构造函数。
- 2 使用隐式生成的 Point 拷贝构造函数初始化成员。
- 3 嵌入式子对象。

每当创建 Square 实例时，其每个子对象都会随之创建，因此所有三个对象占据一块连续的内存。销毁 Square 实例时，其所有子对象也会被销毁。

Square 由两个 Point 对象组成。由于 Point 没有默认构造函数，13 你必须在 Square 的成员初始化列表中正确初始化每个 Point 子对象，14

示例 2.23 是创建所讨论类的实例的客户端代码。

```
EXAMPLE 2.23 src/subobject/subobject.cpp

#include "subobject.h"

int main() {
    Square sq(3,4,5,6);
    Point p1(2,3), p2(8, 9);
    Square sq2(p1, p2);
}
```

尽管未为 Square 定义析构函数，但每当包含对象被销毁时，其每个 Point 子对象都会被正确销毁。如你在第 2.5.1 节中观察到的，这是组合的一个示例，将在第 6.9 节中更详细地讨论。

```
point destroyed: (8, 9)
point destroyed: (2, 3)
point destroyed: (8, 9)
point destroyed: (2, 3)
point destroyed: (5, 6)
point destroyed: (3, 4)
```

## 2.15 练习：类

- 1. 示例 2.24 至 2.26 是单个程序的一部分。请将它们一起用于以下问题。

13 为什么不？

14 你为什么不能在这里直接初始化 m_x 和 m_y？

### 示例 2.24 src/early-examples/thing/thing.h

```
#ifndef THING_H_
#define THING_H_

class Thing {
public:
	void set(int num, char c);
	void increment();
	void show();

private:
	int m_Number;
	char m_Character;
};
#endif
```

### 示例 2.25 src/early-examples/thing/thing.cpp

```
#include <QTextStream>
#include "thing.h"

void Thing::set(int num, char c) {
	m_Number = num;
	m_Character = c;
}

void Thing::increment() {
	++m_Number;
	++m_Character;
}

void Thing::show() {
	QTextStream cout (stdout);
	cout << m_Number << '\t' << m_Character << endl;
}
```

### 示例 2.26 src/early-examples/thing/thing-demo.cpp

```
#include <TextStream>
#include "thing.h"

void display(Thing t, int n) {
    int i;
    for (i = 0; i < n; ++i)
        t.show();
}

int main() {
    QTextStream cout(stdout);
    Thing t1, t2;
    t1.set(23, 'H');
    t2.set(1234, 'w');
    t1.increment();
    //cout << t1.m_Number;
    display(t1, 3);
    //cout << i << endl;
    t2.show();
    return 0;
}
```

- a. 取消示例 2.26 中两行被注释代码的注释，并尝试使用以下命令构建程序：
  - qmake -project
  - qmake
  - make

解释编译器报告的错误之间的区别。

- b. 向类 Thing 的定义中添加公共成员函数，以便数据成员可以保持私有，而客户端代码仍然可以输出它们的值。

- 2. 根据图 2.5 中的 UML 图，为增强版 Fraction 类定义类及其每个指定的成员函数。你可以使用示例 2.4 作为起点。

![](img/12fdd2321a174fc4308428425c32fe0d_131_0.png)

图 2.5 Fraction 类图

编写一些客户端代码来测试所有新操作，并验证计算是否正确。

- 3. 假设你想为一家匹配雇主和求职者的公司编写应用程序。第一步是设计适当的类。请参考图 2.6 作为起点。在此图中，Person 拥有两个子对象：Employer 和 Position。

![](img/12fdd2321a174fc4308428425c32fe0d_131_1.png)

图 2.6 公司图表

完成此练习，你需要使用前置类声明（第 2.10 节）。

  - a. 根据图 2.6 编写 Person、Position 和 Employer 类。
  - b. 对于 Person::getPosition() 和 getEmployer()，如果该人尚未被公司雇佣，请创建并返回一些有趣的东西。
  - c. 对于 hire(...) 函数，设置 Person 的状态，以便未来对 getPosition() 和 getEmployer() 的调用返回正确结果。
  - d. 在 main() 程序中，创建至少两个 Employer：“StarFleet Federation”和“Borg”。
  - e. 创建至少两名员工：Jean-Luc Picard 和 Wesley Crusher。
  - f. 对于每个类，编写一个 toString() 函数，返回对象的字符串表示。
  - g. 编写一个主程序，创建一些对象，然后打印每家公司的员工列表。

- 4. 批评图 2.6 中显示的设计。你发现了什么问题？特别是，你会如何编写 Employer::getEmployees() 或 Position::getEmployer()？提出如何改进其设计。

- 5. 定义一个类来表示现代汽车，如图 2.7 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_132_0.png)

图 2.7 Hondurota

该类的一些特性如下。

  - 除了四个命名的数据成员外，构造函数还应初始化速度。零似乎是合理的；构造一辆移动的汽车会很尴尬。
  - drive() 函数应相当智能：
    - 如果没有燃料，不应允许汽车行驶。
    - 它应正确调整里程表和燃油量。
    - 它应返回油箱中剩余的燃油量。
    - addFuel() 函数应正确调整燃油量，并返回油箱中结果燃油量。addFuel(0) 应将油箱加满至其容量。

编写客户端代码来测试此类。

- 6. 上一个问题实际上未使用 speed 成员。drive() 函数假设了平均速度并使用了平均燃油消耗率。现在使用 speed 成员使事情更加现实。向 Hondurota 类添加一个具有以下原型的成员函数

```
double highwayDrive(double distance, double speedLimit);
```

返回值是行程的耗时。

在高速公路上驾驶时，通常可以以限速或接近限速的速度行驶。不幸的是，各种事情可能导致交通流动变慢——有时会慢得多。

另一个有趣的因素是改变速度对燃油消耗率的影响。大多数现代汽车都有一个燃油效率最佳的速度（例如，45 mph）。计算在高速公路上行驶特定距离需要多长时间以及行程将消耗多少燃油，正是这个新函数的工作。

  - 编写该函数，使其每分钟更新一次速度、里程表和燃油量，直到行驶完给定距离。
  - 使用 45 mph 作为精确按存储的 m_FuelConsumptionRate 消耗燃油的速度。

