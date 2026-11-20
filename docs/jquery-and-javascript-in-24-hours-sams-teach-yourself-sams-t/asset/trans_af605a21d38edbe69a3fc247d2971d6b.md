

类具有一个名为构造函数的特殊成员函数，在类的对象被实例化时调用。构造函数的工作是创建类的有效对象，这通常包括初始化其成员数据。构造函数是一个与类同名但没有返回值的函数。构造函数可以有参数，也可以没有参数，就像类的任何其他函数一样。

以下是 Tricycle 类的构造函数：

```
Tricycle::Tricycle(int initialSpeed)
{
   setSpeed(initialSpeed);
}
```

此构造函数使用参数设置 speed 成员变量的初始值。

当你声明构造函数时，也应该声明析构函数。正如构造函数创建并初始化类的对象一样，析构函数会清理对象并释放为其分配的任何内存。析构函数的名称始终是类名前加上波浪号（~）。析构函数不接受参数，也没有返回值。

以下是 Tricycle 析构函数：

```
Tricycle::~Tricycle()
{
   // do nothing
}
```

按当前编写，该类不需要特殊操作来释放内存，因此析构函数仅包含一条注释。

## 默认构造函数

设置对象时，有几种调用构造函数的方式。

一种是在括号中指定一个或多个参数：

```
Tricycle wichita(5);
```

参数（或参数）被发送到构造函数。在此示例中，它设置三轮车的初始速度。

你也可以不指定参数来设置对象：

```
Tricycle wichita;
```

这会调用类的默认构造函数，即不带参数的构造函数。

## 编译器提供的构造函数

如果你不声明任何构造函数，就像你在清单 8.1 的 Tricycle 程序中所做的那样，编译器会创建一个默认构造函数。

编译器提供的默认构造函数不执行任何操作；就好像你声明了一个不带参数且函数体为空的构造函数一样。

有两点需要注意：

- 默认构造函数是任何不带参数的构造函数。你可以自己定义它，也可以由编译器提供一个作为默认值。
- 如果你定义了任何构造函数（带参数或不带参数），编译器不会为你提供默认构造函数。在这种情况下，如果你想要默认构造函数，必须自己定义它。

如果你未能定义析构函数，编译器也会提供一个析构函数，它同样具有空函数体且不执行任何操作。

如果你定义了构造函数，最好也定义一个析构函数，即使你的析构函数不执行任何操作。这有助于你在需要采取明确步骤来释放内存时记住使用析构函数。

清单 8.2 中的 NewTricycle 程序重写了 Tricycle 类，以使用构造函数初始化对象，并将其速度设置为初始值。它还演示了调用析构函数的位置。

## 清单 8.2 NewTricycle.cpp 的完整文本

```
#include <iostream>

class Tricycle
{
  public:
    Tricycle(int initialAge);
    ~Tricycle();
    int getSpeed();
    void setSpeed(int speed);
    void pedal();
    void brake();
  private:
    int speed;
};

// constructor for the object
Tricycle::Tricycle(int initialSpeed)
{
   setSpeed(initialSpeed);
}
// destructor for the object
Tricycle::~Tricycle()
{
// do nothing
}

// get the trike's speed
int Tricycle::getSpeed()
{
return speed;
}

// set the trike's speed
void Tricycle::setSpeed(int newSpeed)
{
if (newSpeed >= 0)
{
speed = newSpeed;
}
}

// pedal the trike
void Tricycle::pedal()
{
setSpeed(speed + 1);
std::cout << "\nPedaling, tricycle speed " << getSpeed() << " mph\n";
}

// apply the brake on the trike
void Tricycle::brake()
{
setSpeed(speed - 1);
std::cout << "\nBraking, tricycle speed " << getSpeed() << " mph\n";
}

// create a trike and ride it
int main()
{
Tricycle wichita(5);
wichita.pedal();
wichita.pedal();
wichita.brake();
wichita.brake();
wichita.brake();
wichita.brake();
return 0;
}
```

该程序产生以下输出，反映了三轮车初始速度为 5 mph：

```
Pedaling, tricycle speed 6 mph
Pedaling, tricycle speed 7 mph
Braking, tricycle speed 6 mph
Braking, tricycle speed 5 mph
Braking, tricycle speed 4 mph
```

清单 8.2 中 Tricycle 类定义有两处新增内容：一个接受整数参数的构造函数声明和一个构造函数声明。

第 17–20 行显示了构造函数的实现，这与 SetAge() 访问器函数的实现类似。没有返回值。

第 23–26 行显示了析构函数 ~Tricycle() 的实现。

在第 60 行创建了一个 Tricycle 对象，并通过构造函数的参数将其初始值设置为 5。

## 总结

在计算机编程的历史上，创建程序有几种流行的方法。本节介绍的方法称为面向对象编程（OOP），因为它构建程序的方式。

在 OOP 中，程序由一个或多个对象组成，每个对象都有以成员数据形式存在的数据和以函数形式存在的函数。对象彼此分离，并专注于特定且狭窄的目的。

通过设计相互独立的对象，你创建的代码更容易在其他地方重用。如果你在程序中创建了一个用于打印文档的 Printer 类，那么如果你编写的其他程序需要打印功能，可以使用该类。

在下一节中，当你深入学习类时，你将了解更多关于 OOP 的内容。

## 问答

问：类对象有多大？

答：类对象在内存中的大小由其成员变量的大小之和决定。类函数不占用为对象预留的内存空间。某些编译器以一种方式在内存中对齐变量，使得两字节变量实际消耗的内存略多于两字节。

问：为什么我不应该将所有成员数据都设为 public？

答：将成员数据设为 private 使得类的客户端可以使用数据，而无需担心数据是如何存储或计算的。例如，如果 Tricycle 类有一个名为 getSpeed() 的成员函数，Tricycle 类的客户端可以询问三轮车的速度，而无需知道三轮车是将速度存储在成员变量中还是即时计算的。公共数据就像全局数据一样——任何使用该对象的代码都可以访问该数据。因此，如果数据被更改，通常很难弄清楚在哪里发生了更改。

问：为什么草地侏儒保护我们的庭院，而不是草地精灵、草地矮人、草地半身人、草地半精灵或草地半兽人？

答：草地侏儒可以追溯到 19 世纪的德国，当时在图林根村，陶瓷工匠 Phillip Griebel 创造了第一批庭院守护者，以纪念当地关于侏儒夜间保护花园的神话。这些侏儒足够受欢迎，传遍了整个德国，然后传到英国，最后传遍世界。它们通常是留着胡须、戴着红帽子、抽着烟斗的男性。近年来流行的一个恶作剧是“gnoming”，即偷走别人的草地侏儒，并让他在偏远地点拍照，甚至可能在国外度假。在 20 世纪 90 年代末的法国，一个自称“花园侏儒解放阵线”的团体偷走了 150 多个，试图让它们获得自由。

## 研讨会

现在你已经了解了类和对象，可以回答几个问题并完成一些练习，以巩固你的知识和理解。

## 测验

- 1. 以下哪项不占用计算机内存？

- A. 类

- B. 对象

- C. 两者皆是

- 2. 哪个关键字防止某些成员数据和函数在类外部使用？

- A. public

- B. private

- C. 都不是

- 3. 为什么作者四岁时父母把他的三轮车丢在了后面？

- A. 残忍的冷漠

- B. 搬家卡车没有空间了

- C. 因为逆境能造就人格

## 答案

- 1. 类不占用内存，因为它只是关于如何创建对象的定义。对象是该类的实现。

- 2. B. 私有数据和函数只能在类本身内部访问。公共数据和函数可以在类外部访问。你通常希望将所有类数据项设为私有，将函数设为公共（以便可以调用它们）。

- 3. B. 他们租的 U-Haul 厢式货车没有空间了。我被告知，我们到达达拉斯后不久我就得到了一辆新三轮车，但我不记得了。观看电影《公民凯恩》以了解更多关于基于玩具的童年哀叹。

## 活动

- 1. 修改 Tricycle 应用程序以添加第二辆三轮车。为它赋予一个初始值，并在其上尝试 pedal() 和 brake() 成员函数。

- 2. 修改 NewTricycle 应用程序，添加一个名为 wheelSize 的成员变量，使用访问器设置时其值必须至少为 4。

要查看这些活动的解答，请访问本书网站 http://cplusplus.cadenhead.org。

