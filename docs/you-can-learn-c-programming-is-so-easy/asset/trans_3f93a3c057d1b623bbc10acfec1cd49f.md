

## C++ 语言教程

```
CVector& param)
{
x=param.x;
y=param.y;
return *this;
}
```

事实上，此函数与编译器为该类隐式生成的代码非常相似，前提是我们没有包含用于复制该类对象的 operator= 成员函数。

是的，&a 是 b

## 静态成员

类可以包含静态成员，可以是数据也可以是函数。

类的静态数据成员也被称为“类变量”，因为对于同一个类的所有对象，只有一个唯一的值。它们的内容在该类的不同对象之间没有不同。

例如，它可以用于类中的一个变量，该变量可以包含一个计数器，记录当前已分配的该类对象的数量，如下例所示：

## C++ 语言教程

```cpp
// static members in classes
#include <iostream>
using namespace std;
class CDummy {
public:
    static int n;
    CDummy () { n++; };
    ~CDummy () { n--; };
};
int CDummy::n = 0;
int main () {
    CDummy a;
    CDummy b[5];
    CDummy * c = new CDummy;
    cout << a.n << endl;
    delete c;
    cout << CDummy::n << endl;
    return 0;
}
```

事实上，静态成员具有与全局变量相同的属性，但它们享有类作用域。出于这个原因，并且为了避免它们被多次声明，我们只能在类声明中包含原型（其声明），而不能包含定义（其初始化）。为了初始化静态数据成员，我们必须在类外部的全局作用域中包含一个正式定义，如上例所示：

int CDummy::n = 0;

因为它是同一类所有对象的唯一变量值，因此可以作为该类任何对象的成员来引用，甚至可以直接通过类名引用（当然这仅对静态成员有效）：

cout << a.n;
cout << CDummy::n;

前例中包含的这两个调用引用的是同一个变量：类 CDummy 中由该类所有对象共享的静态变量 n。

再次提醒您，事实上它是一个全局变量。唯一的区别在于它的名称以及类外部可能的访问限制。

正如我们可以在类中包含静态数据一样，我们也可以包含静态函数。它们代表相同的含义：它们是全局函数，调用时就像给定类的对象成员一样。它们只能引用静态数据，绝不能引用类的非静态成员，同样不允许使用关键字 this，因为它引用对象指针，而这些函数实际上不是任何对象的成员，而是类的直接成员。

## C++ 语言教程

## 友元与继承

### 友元函数

原则上，类的私有和受保护成员不能从声明它们的同一类之外访问。但是，此规则不影响友元。

友元是被如此声明的函数或类。

如果我们想将外部函数声明为类的友元，从而允许该函数访问该类的私有和受保护成员，我们可以在类中声明该外部函数的原型，并在其前加上关键字 friend：

```cpp
// friend functions
#include <iostream>
using namespace std;
class CRectangle {
int width, height;
public:
void set_values (int, int);
int area () {return (width * height);}
friend CRectangle duplicate (CRectangle);
};
void CRectangle::set_values (int a, int b) {
width = a;
height = b;
}
CRectangle duplicate (CRectangle rectparam)
{
    CRectangle rectres;
    rectres.width = rectparam.width * 2;
    rectres.height = rectparam.height * 2;
    return (rectres);
}

int main () {
    CRectangle rect, rectb;
    rect.set_values (2, 3);
    rectb = duplicate (rect);
    cout << rectb.area();
    return 0;
}
```

duplicate 函数是 CRectangle 的友元。从该函数内部，我们能够访问 CRectangle 类型不同对象的 width 和 height 成员，它们是私有成员。请注意，无论是在 duplicate() 的声明中，还是在 main() 中随后的使用中，我们都没有将 duplicate 视为 CRectangle 类的成员。它不是！它只是在不成为成员的情况下，拥有访问其私有和受保护成员的权限。

友元函数可以，例如，用于在两个不同的类之间进行操作。一般来说，使用友元函数不符合面向对象编程方法论，因此只要可能，最好使用同一类的成员来与它们进行操作。如前例所示，将 duplicate() 集成到 CRectangle 类中会更简短。

版权所有

## C++ 语言教程

### 友元类

正如我们有可能定义友元函数一样，我们也可以将一个类定义为另一个类的友元，从而授予第一个类访问第二个类的受保护和私有成员的权限。

```cpp
// friend classes
#include <iostream>
using namespace std;
class CSquare;
class CRectangle {
int width, height;
public:
int area ()
{return (width * height);}
void convert (CSquare a);
};
class CSquare {
private:
int side;
public:
void set_side (int a)
{side = a;}
friend class CRectangle;
};
void CRectangle::convert
(CSquare a) {
width = a.side;
height = a.side;
}
int main () {
  CSquare sqr;
  CRectangle rect;
  sqr.set_side(4);
  rect.convert(sqr);
  cout << rect.area();
  return 0;
}
```

在此示例中，我们将 CRectangle 声明为 CSquare 的友元，以便 CRectangle 的成员函数可以访问 CSquare 的受保护和私有成员，更具体地说是 CSquare::side，它描述了正方形的边长。您还可能会在程序开头看到一些新内容：类 CSquare 的空声明。这是必要的，因为在 CRectangle 的声明中我们引用了 CSquare（作为 convert() 中的参数）。CSquare 的定义包含在后面，因此如果我们没有为 CSquare 包含先前的空声明，则该类将不可见于 CRectangle 的定义中。请考虑，如果我们没有明确指定，友谊不是双向的。在我们的示例中，CRectangle 被 CSquare 视为友元类，但 CRectangle 不认为 CSquare 是友元，因此 CRectangle 可以访问 CSquare 的受保护和私有成员，但反之则不行。当然，如果我们愿意，也可以将 CSquare 声明为 CRectangle 的友元。友谊的另一个属性是它们不具有传递性：朋友的朋友不被视为朋友，除非明确指定。

### 类之间的继承

C++ 类的一个关键特性是继承。继承允许创建从其他类派生的类，这样它们就自动包含一些其“父类”的成员，加上其自身的成员。例如，我们假设要声明一系列描述多边形的类，例如我们的 CRectangle 或 CTriangle。它们具有某些共同属性，例如两者都可以仅通过两条边来描述：高和底。

这可以在类的世界中用一个类 CPolygon 来表示，我们从中派生另外两个类：CRectangle 和 CTriangle。

类 CPolygon 将包含两种多边形共有的成员。在我们的例子中：width 和 height。而 CRectangle 和 CTriangle 将是它的派生类，具有不同多边形类型之间不同的特定特性。

从其他类派生的类继承基类的所有可访问成员。这意味着，如果基类包含成员 A，并且我们将其派生到另一个带有名为 B 的另一个成员的类中，则派生类将同时包含成员 A 和 B。

为了从另一个类派生一个类，我们在派生类的声明中使用冒号 (:)，采用以下格式：

class derived_class_name: public base_class_name
{ /*...*/ };

其中 derived_class_name 是派生类的名称，base_class_name 是其所基于的类的名称。public 访问说明符可以被其他访问说明符 protected 和 private 替换。此访问说明符描述了从基类继承的成员的最低访问级别。

