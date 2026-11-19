

15.4 判断正误？从派生类调用构造函数时，其基类的无参构造函数总是被调用。

15.5 运行程序(a)的输出是什么？编译程序(b)时会出现什么问题？

```cpp
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent()
    {
        cout << "Parent's no-arg constructor is invoked";
    }
};
class Child: public Parent
{
};
int main()
{
    Child c;
    return 0;
}
```

```cpp
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent(int x)
    {
    }
};
class Child: public Parent
{
};
int main()
{
    Child c;
    return 0;
}
```

15.6 显示以下代码的输出：

```cpp
#include <iostream>
using namespace std;
class Parent
{
public:
    Parent()
    {
        cout << "Parent's no-arg constructor is invoked" << endl;
    }
    ~Parent()
    {
        cout << "Parent's destructor is invoked" << endl;
    }
};
class Child: public Parent
{
public:
    Child()
    {
        cout << "Child's no-arg constructor is invoked" << endl;
    }
    ~Child()
    {
        cout << "Child's destructor is invoked" << endl;
    }
};
int main()
{
    Child c1;
    Child c2;
    return 0;
}
```

- 15.7 如果基类有自定义的拷贝构造函数和赋值运算符，你应该如何在派生类中定义拷贝构造函数和赋值运算符？
- 15.8 如果基类有自定义的析构函数，你是否需要在派生类中实现析构函数？

## 15.5 重定义函数

基类中定义的函数可以在派生类中重定义。

toString() 函数在 GeometricObject 类中定义，用于返回字符串“Geometric object”（清单 15.2 中的第 35–38 行），如下所示：

```cpp
string GeometricObject::toString() const
{
    return "Geometric object";
}
```

要在派生类中重定义基类的函数，需要在派生类的头文件中添加函数原型，并在派生类的实现文件中为该函数提供新的实现。

toString() 函数在 Circle 类中被重定义（清单 15.4 中的第 55–58 行），如下所示：

```cpp
string Circle::toString() const
{
    return "Circle object";
}
```

toString() 函数在 Rectangle 类中被重定义（清单 15.6 中的第 63–66 行），如下所示：

```cpp
string Rectangle::toString() const
{
    return "Rectangle object";
}
```

因此，以下代码

```cpp
create GeometricObject invoke toString
1 GeometricObject shape;
2 cout << "shape.toString() returns " << shape.toString() << endl;
3
4 Circle circle(5);
5 cout << "circle.toString() returns " << circle.toString() << endl;
6
7 Rectangle rectangle(4, 6);
8 cout << "rectangle.toString() returns "
9 << rectangle.toString() << endl;
```

显示：

```
shape.toString() returns Geometric object
circle.toString() returns Circle object
rectangle.toString() returns Rectangle object
```

代码在第 1 行创建一个 GeometricObject。第 2 行调用在 GeometricObject 中定义的 toString 函数，因为 shape 的类型是 GeometricObject。

代码在第 4 行创建一个 Circle 对象。第 5 行调用在 Circle 中定义的 toString 函数，因为 circle 的类型是 Circle。

代码在第 7 行创建一个 Rectangle 对象。第 9 行调用 toString 函数，因为 rectangle 的类型是 Rectangle。

如果你希望在调用对象 circle 上调用 GeometricObject 类中定义的 toString 函数，请使用带有基类名的作用域解析运算符 (::)。例如，以下代码

```cpp
Circle circle(5);
cout << "circle.toString() returns " << circle.toString() << endl;
cout << "Invoke the base class's toString() to return "
<< circle.GeometricObject::toString();
```

显示：

```
circle.toString() returns Circle object
Invoke the base class's toString() to return Geometric object
```

> **注意**
> 在第 6.7 节“重载函数”中，你学习了函数重载。重载函数是一种提供多个同名但具有不同签名以区分它们的函数的方法。要重定义函数，该函数必须在派生类中使用与基类相同的签名和相同的返回类型来定义。

- 15.9 重载函数和重定义函数有什么区别？
- 15.10 判断正误？(1) 你可以重定义基类中定义的私有函数。(2) 你可以重定义基类中定义的静态函数。(3) 你可以重定义构造函数。

## 15.6 多态性

多态性意味着超类型的变量可以引用子类型对象。

面向对象编程的三大支柱是封装、继承和多态性。你已经学习了前两个。本节介绍多态性。

首先，让我们定义两个有用的术语：子类型和超类型。一个类定义一个类型。由派生类定义的类型称为子类型，由其基类定义的类型称为超类型。因此，你可以说 Circle 是 GeometricObject 的子类型，而 GeometricObject 是 Circle 的超类型。

继承关系使派生类能够从其基类继承特征并添加新特征。派生类是其基类的特化；派生类的每个实例也是其基类的实例，但反之则不然。例如，每个圆都是几何对象，但并非每个几何对象都是圆。因此，你始终可以将派生类的实例传递给其基类类型的参数。考虑清单 15.9 中的代码。

### 清单 15.9 PolymorphismDemo.cpp

```cpp
#include <iostream>
#include "GeometricObject.h"
#include "DerivedCircle.h"
#include "DerivedRectangle.h"

using namespace std;

void displayGeometricObject(const GeometricObject& g)
{
    cout << g.toString() << endl;
}

int main()
{
    GeometricObject geometricObject;
    displayGeometricObject(geometricObject);

    Circle circle(5);
    displayGeometricObject(circle);

    Rectangle rectangle(4, 6);
    displayGeometricObject(rectangle);

    return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_600_0.png)

函数 displayGeometricObject（第 8 行）接受 GeometricObject 类型的参数。你可以通过传递 GeometricObject、Circle 和 Rectangle 的任何实例来调用 displayGeometricObject（第 16、19、22 行）。派生类的对象可以在任何使用其基类对象的地方使用。这通常被称为多态性（源自希腊语，意为“多种形式”）。简单来说，多态性意味着超类型的变量可以引用子类型对象。

## 15.11 什么是子类型和超类型？什么是多态性？

## 15.7 虚函数和动态绑定

函数可以在继承链上的多个类中实现。虚函数使系统能够根据对象的实际类型在运行时决定调用哪个函数。

清单 15.9 中的程序定义了 displayGeometricObject 函数，该函数在 GeometricObject 上调用 toString 函数（第 10 行）。

displayGeometricObject 函数在第 16、19、22 行被调用，分别传递 GeometricObject、Circle 和 Rectangle 的对象。如输出所示，类 GeometricObject 中定义的 toString() 函数被调用。当执行 displayGeometricObject(circle) 时，你能否调用类 Circle 中定义的 toString() 函数；当执行 displayGeometricObject(rectangle) 时，调用 Rectangle 中定义的 toString() 函数；当执行 displayGeometricObject(geometricObject) 时，调用 GeometricObject 中定义的 toString() 函数？你只需在基类 GeometricObject 中将 toString 声明为虚函数即可实现。

假设你将清单 15.1 中的第 15 行替换为以下函数声明：

```cpp
virtual string toString() const;
```

现在如果你重新运行清单 15.9，将看到以下输出：

![](img/a3e51f581794c1a71fc8822a36605679_601_0.png)

当 toString() 函数在基类中定义为虚函数时，C++ 会在运行时动态确定调用哪个 toString() 函数。当调用 displayGeometricObject(circle) 时，一个 Circle 对象通过引用传递给 g。由于 g 引用的是 Circle 类型的对象，因此调用类 Circle 中定义的 toString 函数。在运行时确定调用哪个函数的能力称为动态绑定。

> **注意** 在 C++ 中，在派生类中重定义虚函数称为重写函数。

要为函数启用动态绑定，需要做两件事：

- 该函数必须在基类中定义为虚函数。
- 引用对象的变量必须在虚函数中通过引用传递或作为指针传递。

清单 15.9 通过引用将对象传递给参数（第 8 行）；或者，你可以通过传递指针来重写第 8–11 行，如清单 15.10 所示：

### 清单 15.10 VirtualFunctionDemoUsingPointer.cpp

```cpp
#include <iostream>
#include "GeometricObject.h" // toString() is defined virtual now
#include "DerivedCircle.h"
#include "DerivedRectangle.h"

using namespace std;

void displayGeometricObject(const GeometricObject* g)
{
   cout << (*g).toString() << endl;
}

int main()
```

