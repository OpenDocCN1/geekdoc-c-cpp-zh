

访问器使您能够将数据存储的细节与数据的使用方式分开。如果您以后更改数据的存储方式，就不需要重写使用数据的函数。

您将在下一节中创建访问器。

## 实现成员函数

您声明的每个类成员函数也必须定义。

成员函数定义以类名开头，后跟作用域解析运算符（::）和函数名。以下是示例：

```
void Tricycle::pedal()
{
    std::cout << "Pedaling trike\n";
}
```

类函数与普通函数具有相同的功能；它们可以有参数并返回一个值。

清单8.1中的Tricycle程序定义了一个Tricycle类并对其进行了试驾。

### LISTING 8.1 The Full Text of Tricycle.cpp

```
1: #include <iostream>
2:
3: class Tricycle
4: {
5: public:
6:     int getSpeed();
7:     void setSpeed(int speed);
8:     void pedal();
9:     void brake();
10: private:
11:     int speed;
12: };
13:
14: // get the trike's speed
15: int Tricycle::getSpeed()
16: {
17:     return speed;
18: }
19:
20: // set the trike's speed
21: void Tricycle::setSpeed(int newSpeed)
22: {
23:     if (newSpeed >= 0)
24:         speed = newSpeed;
25: }
26:
27: // pedal the trike
28:
29:
30: void Tricycle::pedal()
31: {
32: setSpeed(speed + 1);
33: std::cout << "\nPedaling; tricycle speed " << speed << " mph\n";
34: }
35:
36: // apply the brake on the trike
37: void Tricycle::brake()
38: {
39: setSpeed(speed - 1);
40: std::cout << "\nBraking; tricycle speed " << speed << " mph\n";
41: }
42:
43: // create a trike and ride it
44: int main()
45: {
46: Tricycle wichita;
47: wichita.setSpeed(0);
48: wichita.pedal();
49: wichita.pedal();
50: wichita.brake();
51: wichita.brake();
52: wichita.brake();
53: return 0;
54: }
```

Tricycle程序创建一个Tricycle对象，将其初始速度设置为0，并多次调用pedal()和brake()成员函数。这些函数分别增加和降低速度。以下是输出：

```
Pedaling; tricycle speed 1 mph
Pedaling; tricycle speed 2 mph
Braking; tricycle speed 1 mph
Braking; tricycle speed 0 mph
Braking; tricycle speed 0 mph
```

第3-12行包含Tricycle类的定义。第5行包含关键字public，它告诉编译器后面是一组公共成员。第6行有公共访问器getSpeed()的声明，它提供对第11行声明的私有成员变量speed的访问。第7行有公共访问器setSpeed()，它接受一个整数作为参数并将speed设置为该参数的值。

第10行开始私有部分，其中仅包含私有成员变量speed的声明。

第15-18行包含成员函数getSpeed()的定义。该函数不接受参数；它返回一个整数。请注意，类成员函数包括类名、后跟两个冒号和函数名。此语法告诉编译器，您在此处定义的getSpeed()函数就是您在Tricycle类中声明的那个。除了这个标题行之外，getSpeed()函数的创建方式与任何函数相同。

getSpeed()函数只有一条语句，即返回成员变量speed的值。程序的main()函数无法访问speed，因为它在Tricycle类中是私有的。main()函数可以访问公共函数getSpeed()。因为getSpeed()是类的函数，所以它可以完全访问其speed变量。这种访问使该函数能够将speed的值返回给main()。

第21-27行包含setSpeed()函数的定义。它接受一个整数参数，并将speed的值设置为该参数的值，但仅当该参数大于或等于0时才设置。通过使用访问器并将speed设为私有，类控制变量的设置方式。这种对负速度的限制就是一个示例。

第30行开始pedal()函数。该函数通过调用setSpeed()将三轮车的速度增加1，并在加速后显示当前速度。

第37行开始brake()函数，它通过调用setSpeed()将速度降低1并显示当前速度。如果speed等于0，则降低速度的尝试会失败，因为0英里/小时是三轮车能行驶的最慢速度。

第44行以main()函数开始程序主体。创建一个名为Wichita的Tricycle对象，并将其初始速度设置为0。调用Tricycle对象的pedal()和brake()函数来更改速度。

第52行对brake()的最后一次调用表明速度不会低于0。如输出所示，三轮车在第51行时已经停止。

## 创建和删除对象

定义整数等内置类型有两种方法。一种方法是先定义变量，然后在程序后面为其赋值：

```
int weight;
weight = 7;
```

或者，您可以定义整数并立即初始化它：

```
int weight = 7;
```

初始化将变量的定义与其初始赋值合并。没有什么能阻止您以后更改该值，但初始化确保变量始终有一个值。

类有一个特殊的成员函数，称为构造函数，在实例化类的对象时调用。构造函数的工作是创建类的有效对象，这通常包括初始化其成员数据。构造函数是一个与类同名但没有返回值的函数。构造函数可以有参数，也可以没有参数，就像类的任何其他函数一样。

以下是Tricycle类的构造函数：

```
Tricycle::Tricycle(int initialSpeed)
{
    setSpeed(initialSpeed);
}
```

此构造函数使用参数设置speed成员变量的初始值。

当您声明构造函数时，也应该声明析构函数。正如构造函数创建和初始化类的对象一样，析构函数会清理对象并释放为其分配的任何内存。析构函数始终以波浪号（~）开头，后跟类名。析构函数不接受参数且没有返回值。

以下是Tricycle析构函数：

```
Tricycle::~Tricycle()
{
    // do nothing
}
```

该类的析构函数不需要特殊操作来释放内存，因此它只包含一个注释。

### 默认构造函数

设置对象时，有几种调用构造函数的方式。

一种是在括号中指定一个或多个参数：

```
Tricycle wichita(5);
```

参数（或参数）被发送到构造函数。在此示例中，它设置三轮车的初始速度。

您也可以不指定参数来设置对象：

```
Tricycle wichita;
```

这调用类的默认构造函数，即没有参数的构造函数。

### 编译器提供的构造函数

如果您不声明任何构造函数，就像您在清单8.1的Tricycle程序中所做的那样，编译器会为您创建一个默认构造函数。

编译器提供的默认构造函数不执行任何操作；就好像您声明了一个没有参数且主体为空的构造函数一样。

有两点需要注意：

- 默认构造函数是任何不接受参数的构造函数。您可以自己定义它，也可以从编译器获取默认构造函数。
- 如果您定义了任何构造函数（带参数或不带参数），编译器不会为您提供默认构造函数。在这种情况下，如果您想要默认构造函数，必须自己定义它。

如果您未能定义析构函数，编译器也会提供一个析构函数，它也有空主体且不执行任何操作。

如果您定义了构造函数，请务必定义析构函数，即使您的析构函数不执行任何操作。虽然默认析构函数可以正确工作，但定义自己的析构函数也没有坏处。

清单8.2中的NewTricycle程序重写了Tricycle类，以使用构造函数初始化对象，将其速度设置为初始值。它还演示了调用析构函数的位置。

### LISTING 8.2 The Full Text of NewTricycle.cpp

```
1: #include <iostream>
2:
3: class Tricycle
4: {
5: public:
6: Tricycle(int initialAge);
7: ~Tricycle();
8: int getSpeed();
9: void setSpeed(int speed);
10: void pedal();
11: void brake();
12: private:
13: int speed;
14: };
15:
16: // constructor for the object
17: Tricycle::Tricycle(int initialSpeed)
18: {
19: setSpeed(initialSpeed);
20: }
21:
22: // destructor for the object

