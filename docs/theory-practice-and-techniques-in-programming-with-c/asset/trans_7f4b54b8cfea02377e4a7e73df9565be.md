

// 调用 print 函数打印整数

```
pd.print(5);
```

// 调用 print 函数打印浮点数

```
pd.print(500.263);
```

// 调用 print 函数打印字符

```
pd.print("Hello C++");
```

```
return 0;
}
```

当编译并运行上述代码时，它将产生以下结果：

```
Printing int: 5
Printing float: 500.263
Printing character: Hello C++
```

你可以重新定义或重载 C++ 中可用的大多数内置运算符。因此，程序员也可以使用运算符来处理用户自定义类型。

重载的运算符是具有特殊名称的函数，这些名称由关键字 `operator` 加上正在定义的运算符符号组成。与其他任何函数一样，重载的运算符具有返回类型和参数列表。

```
Box operator+(const Box&);
```

声明了一个加法运算符，可用于将两个 Box 对象相加并返回最终的 Box 对象。大多数重载运算符可以定义为普通的非成员函数，也可以定义为类成员函数。如果我们将上述函数定义为一个类的非成员函数，则我们需要为每个操作数传递两个参数，如下所示：

```
Box operator+(const Box&, const Box&);
```

以下是一个示例，展示了使用成员函数实现运算符重载的概念。在这里，传入一个对象作为参数，该对象的属性将通过此对象访问；而调用此运算符的对象可以通过该运算符访问，如下所述：

```
#include <iostream>
using namespace std;
class Box {
public:
double getVolume(void) {
return length * breadth * height;
}
void setLength( double len ) {
length = len;
}
void setBreadth( double bre ) {
breadth = bre;
}
void setHeight( double hei ) {
height = hei;
}
// 重载 + 运算符以添加两个 Box 对象。
Box operator+(const Box& b) {
Box box;
box.length = this->length + b.length;
box.breadth = this->breadth + b.breadth;
box.height = this->height + b.height;
return box;
}
private:
double length; // 盒子的长度
double breadth; // 盒子的宽度
double height; // 盒子的高度
};
```

```
// 程序的主函数
int main() {
Box Box1; // 声明类型为 Box 的 Box1
Box Box2; // 声明类型为 Box 的 Box2
Box Box3; // 声明类型为 Box 的 Box3
double volume = 0.0; // 在此处存储盒子的体积

// 盒子 1 的规格
Box1.setLength(6.0);
Box1.setBreadth(7.0);
Box1.setHeight(5.0);

// 盒子 2 的规格
Box2.setLength(12.0);
Box2.setBreadth(13.0);
Box2.setHeight(10.0);

// 盒子 1 的体积
volume = Box1.getVolume();
cout << "Volume of Box1 : " << volume <<endl;

// 盒子 2 的体积
volume = Box2.getVolume();
cout << "Volume of Box2 : " << volume <<endl;

// 如下添加两个对象：
Box3 = Box1 + Box2;

// 盒子 3 的体积
volume = Box3.getVolume();
cout << "Volume of Box3 : " << volume <<endl;

return 0;
}
```

当编译并运行上述代码时，它将产生以下结果：

- Volume of Box1 : 210
- Volume of Box2 : 1560
- Volume of Box3 : 5400

## 函数或方法重载

传统语言（如 C）的程序员通常被告知，每个函数都是独特的，具有唯一的名称。函数被调用以执行特定操作，并且必须严格按照给定类型和相同顺序的参数数量来调用。假设我们调用一个函数来添加两个浮点数，那么我们必须仅以两个浮点数作为参数来调用该函数。如果不小心以两个整数或两个字符调用，可能会导致错误。但在面向对象编程（OOP）中，我们可以定义多个具有相同名称但参数类型不同的函数。我们可以有一个名为 ‘add’ 的函数，其参数为两个浮点数；另一个名为 ‘add’ 的函数，其参数为三个整数；以及第三个名为 ‘add’ 的函数，其参数为四个双精度数，所有这些都在同一个程序中。当我们以四个双精度数调用函数 ‘add’ 时，将调用具有四个双精度数的函数；类似地，如果我们以三个整数调用 ‘add’，则将调用相应的函数。这个概念也被称为函数或方法重载。

让我们看一个示例来说明这个概念。

### 程序 3.4

```
//演示函数重载

// 使用三个对象
#include<iostream>

using namespace std;

class MethOl {

public:
void add(int a, int b, int c){
cout<<"Sum = "<<(a+b+c)<<"\n";
}

void add(float a, float b){
cout<<"Sum = "<<(a+b)<<"\n";
}

void add(double a, double b, double c, double d){
cout<<"Sum = "<<(a+b+c+d)<<"\n";
}
};

int main() {

MethOl intadd;

intadd.add(10, 20, 30);

MethOl floatadd;

floatadd.add(10.5f, 20.5f);

MethOl doubadd;

doubadd.add(10.5, 20.5, 25.0, 17.3);

}
```

### 程序 3.4 的结果

Sum = 60

Sum = 31

Sum = 73.3

查看该程序及其结果。我们定义了三个名为 `add` 的函数，但具有不同的参数集——一个具有三个 `int` 类型变量，第二个具有两个 `float` 类型变量，第三个具有四个 `double` 类型变量。在 `main` 函数中，我们创建三个分别名为 `intadd`、`floatadd` 和 `doubadd` 的对象。然后，我们使用相应类型的数据调用相应的 `add` 函数。请注意，在上述示例中，返回数据类型是相似的。它们也可以是不同的。**函数重载**并不考虑返回数据类型的差异。还请注意，上述示例不包含任何数据成员。

让我们看看是否可以避免像上面示例中那样创建三个对象。下面给出了一个修订后的程序，它创建一个单对象 `xadd` 用于添加各种类型的数字：

在某些编程语言中，**函数重载**或方法重载是指创建多个同名的方法但具有不同实现的能力。

### 程序 3.5

```
//演示函数重载

// 使用单个对象
#include<iostream>

using namespace std;

class MethOl {

public:

void add(int a, int b, int c){
cout<<"\n Sum = "<<(a+b+c);
}

void add(float a, float b){
cout<<"\n Sum = "<<(a+b);
}

void add(double a, double b, double c, double d) {
cout<<"\n Sum = "<<(a+b+c+d);
}
};

int main() {

MethOl xadd;

xadd.add(10, 20, 30);

xadd.add(10.5f, 20.5f);

xadd.add(10.5, 20.5, 25.0, 17.3);
}

```

这个例子有什么不同？我们只创建了一个对象 xadd，并添加了正确类型和数量的 int、float 和 double。之前示例和这个示例之间没有其他区别。现在，请查看此程序的结果。

### 程序 3.5 的结果

- Sum = 60
- Sum = 31
- Sum = 73.3

我们得到了相同的结果。因此，使用相同的对象和函数名称，我们能够使用不同类型的数据执行相似的操作。这就是函数重载。人们可能会想知道，我们是不是缺乏函数名称？不，那不是重点。假设在上述程序中，我们为添加三种不同数据类型提供了三个名称，那么我们是在提供三个接口。通过函数重载，我们将执行许多相似类型操作的接口数量减少到一个。这就是其优势。

关于函数重载，需要注意的重要一点是，通过单个接口，我们能够访问多个函数。因此，它也被称为多态性。这是一种简单类型的多态性。同名函数具有不同的签名。签名无非就是参数。返回数据类型的差异不是重载的考量因素，但差异必须在于参数集。差异可以在于参数的类型、参数的数量，或者两者兼有，正如上述程序所示。

虽然重载旨在提供一个共同接口来执行相似的操作，但这并非强制性的。让我们重载函数，但执行不相似的操作。以下示例说明了这一概念。

### 程序 3.6

```
/*演示用于不同操作的函数重载*/

#include<iostream>
using namespace std;

class MethOl {
public:
void add(int a, int b, int c){
cout<<"\nSum = "<< (a+b+c);
}

}
```

![](img/a731e61117de9fb6458a81831effc8ca_144_0.png)

理论

