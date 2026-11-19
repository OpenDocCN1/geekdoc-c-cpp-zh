

## 9.3 示例：定义类和创建对象

类是对象的定义，对象是从类中创建的。

清单 9.1 是一个演示类和对象的程序。它构建半径分别为 1.0、25 和 125 的三个圆对象，并显示每个对象的半径和面积。将第二个对象的半径更改为 100，并显示其新半径和面积。

```cpp
LISTING 9.1 TestCircle.cpp
1 #include <iostream>
2 using namespace std;
3
4 class Circle
5 {
6 public:
7 // The radius of this circle
8 double radius;
9
10 // Construct a default circle object
11 Circle()
12 {
13 radius = 1;
14 }
15
16 // Construct a circle object
17 Circle(double newRadius)
18 {
19 radius = newRadius;
20 }
21
22 // Return the area of this circle
23 double getArea()
24 {
25 return radius * radius * 3.14159;
26 }
27 // Must place a semicolon here
28
29 int main()
30 {
31 Circle circle1(1.0);
32 Circle circle2(25);
33 Circle circle3(125);
34
35 cout << "The area of the circle of radius "
36 << circle1.radius << " is " << circle1.getArea() << endl;
37 cout << "The area of the circle of radius "
38 << circle2.radius << " is " << circle2.getArea() << endl;
39 cout << "The area of the circle of radius "
40 << circle3.radius << " is " << circle3.getArea() << endl;
41
42 // Modify circle radius
43 circle2.radius = 100;
44 cout << "The area of the circle of radius "
45 << circle2.radius << " is " << circle2.getArea() << endl;
46
47 return 0;
48 }
```

```
The area of the circle of radius 1 is 3.14159
The area of the circle of radius 25 is 1963.49
The area of the circle of radius 125 is 49087.3
The area of the circle of radius 100 is 31415.9
```

类在第 4–27 行中定义。不要忘记第 27 行中的分号 (;) 是必需的。第 6 行中的 public 关键字表示所有数据字段、构造函数和函数都可以从类的对象中访问。如果不使用 public 关键字，默认可见性为 private。私有可见性将在第 9.8 节中介绍。

main 函数创建三个名为 circle1、circle2 和 circle3 的对象，半径分别为 1.0、25 和 125（第 31–33 行）。这些对象具有不同的半径但相同的函数。因此，可以使用 getArea() 函数计算它们各自的面积。数据字段可以通过对象访问，分别为 circle1.radius、circle2.radius 和 circle3.radius。函数通过 circle1.getArea()、circle2.getArea() 和 circle3.getArea() 分别调用。

这三个对象是独立的。circle2 的半径在第 43 行更改为 100。对象的新半径和面积在第 44–45 行显示。

作为另一个示例，考虑电视机。每台电视都是一个对象，具有状态（当前频道、当前音量、开启或关闭）和行为（更改频道、调整音量、开启/关闭）。可以使用类来建模电视机。该类的 UML 图如图 9.4 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_369_0.png)

图 9.4 TV 类模拟电视机。

清单 9.2 给出了一个定义 TV 类并使用 TV 类创建两个对象的程序。

```cpp
LISTING 9.2 TV.cpp
1 #include <iostream>
2 using namespace std;
3 
4 class TV
5 {
6 public:
7 int channel;
8 int volumeLevel; // Default volume level is 1
9 bool on; // By default TV is off
10 TV()
11 {
12 channel = 1; // Default channel is 1
13 volumeLevel = 1; // Default volume level is 1
14 on = false; // By default TV is off
15 }
16 
17 void turnOn()
18 {
19 on = true;
20 }
21 
22 void turnOff()
23 {
24 on = false;
25 }
26 
27 
28 void setChannel(int newChannel)
29 {
30 if (on && newChannel >= 1 && newChannel <= 120)
31 channel = newChannel;
32 }
33 
34 
35 void setVolume(int newVolumeLevel)
36 {
37 if (on && newVolumeLevel >= 1 && newVolumeLevel <= 7)
38 volumeLevel = newVolumeLevel;
39 }
40 
41 void channelUp()
42 {
43 if (on && channel < 120)
44 channel++;
45 }
46 
47 void channelDown()
48 {
49 if (on && channel > 1)
50 channel--;
51 }
52 
53 void volumeUp()
54 {
55 if (on && volumeLevel < 7)
56 volumeLevel++;
57 }
58 
59 void volumeDown()
60 {
61 if (on && volumeLevel > 1)
62 volumeLevel--;
63 }
64 
65 int main()
66 {
67 TV tv1;
68 tv1.turnOn();
69 tv1.setChannel(30);
70 tv1.setVolume(3);
71 
72 TV tv2;
73 tv2.turnOn();
74 tv2.channelUp();
75 tv2.channelUp();
76 tv2.volumeUp();
77 
78 cout << "tv1's channel is " << tv1.channel
79 << " and volume level is " << tv1.volumeLevel << endl;
80 cout << "tv2's channel is " << tv2.channel
81 << " and volume level is " << tv2.volumeLevel << endl;
82 
83 return 0;
84 }
```

```
tv1's channel is 30 and volume level is 3
tv2's channel is 3 and volume level is 2
```

请注意，如果电视未开启，频道和音量不会更改。在更改频道或音量之前，会检查当前值以确保频道和音量在正确范围内。

程序在第 67 行和第 72 行创建两个对象，并在对象上调用函数以执行设置频道和音量以及增加频道和音量的操作。程序在第 78–81 行显示对象的状态。函数使用类似 tv1.turnOn()（第 68 行）的语法调用。数据字段使用类似 tv1.channel（第 78 行）的语法访问。

这些示例让您初步了解了类和对象。您可能对构造函数和对象、访问数据字段和调用对象函数有很多疑问。接下来的各节将详细讨论这些问题。

## 9.4 构造函数

构造函数在创建对象时被调用。

构造函数是一种特殊的函数，具有三个特点：

- 构造函数必须与类本身同名。
- 构造函数没有返回类型——甚至不是 void。
- 构造函数在创建对象时调用。构造函数执行初始化对象的角色。

构造函数与定义的类具有完全相同的名称。像常规函数一样，构造函数可以重载（即，具有相同名称但不同签名的多个构造函数），这使得使用不同数据值集构造对象变得容易。

在构造函数前放置 void 关键字是一个常见错误。例如，

```cpp
void Circle()
{
}
```

大多数 C++ 编译器会报告错误，但有些会将其视为常规函数，而不是构造函数。

构造函数用于初始化数据字段。数据字段 radius 没有初始值，因此必须在构造函数中初始化（清单 9.1 中的第 13 行和第 19 行）。请注意，变量（局部或全局）可以在一条语句中声明和初始化，但作为类成员，数据字段不能在声明时初始化。例如，将清单 9.1 中的第 8 行替换为

```cpp
double radius = 5; // Wrong for data field declaration
```

类通常提供一个不带参数的构造函数（例如，Circle()）。这样的构造函数称为无参数构造函数。

类可以在没有构造函数的情况下定义。在这种情况下，类中会隐式定义一个具有空函数体的无参数构造函数。称为默认构造函数，如果类中没有显式定义构造函数，则会自动提供它。

数据字段可以在构造函数中使用初始化列表进行初始化，语法如下：

```cpp
ClassName(parameterList)
{
    : datafield1(value1), datafield2(value2) // Initializer list
    // Additional statements if needed
}
```

初始化列表用 value1 初始化 datafield1，用 value2 初始化 datafield2。例如，

![](img/ee1edca5e149dc7b6a059a942086b278_372_0.png)

(b) 中的构造函数不使用初始化列表，实际上比 (a) 中的构造函数更直观。但是，使用初始化列表是初始化没有无参数构造函数的对象数据字段所必需的。这是一个高级主题，在配套网站的 Supplement IV.E 中介绍。

## 9.5 构造和使用对象

> 对象的数据和函数可以通过对象名称通过点 (.) 运算符访问。

在创建对象时调用构造函数。使用无参数构造函数创建对象的语法是

```cpp
ClassName objectName;
```

例如，以下声明通过调用 Circle 类的无参数构造函数创建一个名为 circle1 的对象。

```cpp
Circle circle1;
```

使用带参数的构造函数创建对象的语法是

```cpp
ClassName objectName(arguments);
```

