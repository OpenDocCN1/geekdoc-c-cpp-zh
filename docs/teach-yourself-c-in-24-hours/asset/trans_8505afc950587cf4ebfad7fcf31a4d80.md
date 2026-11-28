

## 清单 18.2 续

```cpp
24: public:
25: Dog() { std::cout << "Dog constructor ...\n"; }
26: ~Dog() { std::cout << "Dog destructor ...\n"; }
27: void speak() const { std::cout << "Woof!\n"; }
28: };
29:
30: int main()
31: {
32: const int numberMammals = 3;
33: Mammal* zoo[numberMammals];
34: Mammal* pMammal;
35: int choice, i;
36: for (i = 0; i < numberMammals; i++)
37: {
38: std::cout << "(1)Dog (2)Cat: ";
39: std::cin >> choice;
40: if (choice == 1)
41: pMammal = new Dog;
42: else
43: pMammal = new Cat;
44: zoo[i] = pMammal;
45: }
46:
47: std::cout << "\n";
48:
49: for (i = 0; i < numberMammals; i++)
50: {
51: zoo[i]->speak();
52:
53: Cat *pRealCat = dynamic_cast<Cat *> (zoo[i]);
54: if (pRealCat)
55: pRealCat->purr();
56: else
57: std::cout << "Uh oh, not a cat!\n";
58:
59: delete zoo[i];
60: std::cout << "\n";
61: }
62:
63: return 0;
64: }
```

运行 Mammal13 时，系统会要求你三次创建 Dog 对象或 Cat 对象。第三次响应后，每个对象都会通过单独调用 speak() 或同时调用 speak() 和 purr() 进行测试。示例输出如下：

```
(1)Dog (2)Cat: 1
Mammal constructor ...
Dog constructor ...
(1)Dog (2)Cat: 2
Mammal constructor ...
Dog constructor ...
Cat constructor ...
(1)Dog (2)Cat: 1
Mammal constructor ...
Dog constructor ...

Woof!
Uh oh, not a cat!
Mammal destructor ...

Meow
rrrrrrrrrr
Mammal destructor ...

Woof!
Uh oh, not a cat!
Mammal destructor ...
```

在第 38–45 行，用户被要求选择向 Mammal 指针数组中添加 Cat 对象或 Dog 对象。第 50 行遍历数组，在第 52 行调用每个对象的虚拟 speak() 方法。这些函数以多态方式响应：猫会喵喵叫，狗会汪汪叫！

Cat 对象应该发出咕噜声，但 purr() 函数不得在 Dog 对象上调用。第 54 行的 dynamic_cast 运算符确保该对象是 Cat。如果是，则指针不等于空指针，并通过第 55 行的条件测试。

## 抽象数据类型

通常，你会一起创建一个类层次结构。例如，你可以创建一个 Shape 类作为基类，从中派生 Rectangle 和 Circle。从 Rectangle 中，你可以派生 Square 作为 Rectangle 的特例。

每个派生类都会重写 draw() 方法、getArea() 方法等等。清单 18.3 展示了 Shape 类及其派生 Circle 类和 Rectangle 类的精简实现。

## 清单 18.3 Shape.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: class Shape
4: {
5: public:
6: Shape() {}
7: virtual ~Shape() {}
8: virtual long getArea() { return -1; } // error
9: virtual long getPerim() { return -1; }
10: virtual void draw() {}
11: };
12:
13: class Circle : public Shape
14: {
15: public:
16: Circle(int newRadius):radius(newRadius) {}
17: ~Circle() {}
18: long getArea() { return 3 * radius * radius; }
19: long getPerim() { return 9 * radius; }
20: void draw();
21: private:
22: int radius;
23: int circumference;
24: };
25:
26: void Circle::draw()
27: {
28: std::cout << "Circle drawing routine here!\n";
29: }
30:
31: class Rectangle : public Shape
32: {
33: public:
34: Rectangle(int newLen, int newWidth):
35: length(newLen), width(newWidth) {}
36: virtual ~Rectangle() {}
37: virtual long getArea() { return length * width; }
38: virtual long getPerim() { return 2 * length + 2 * width; }
39: virtual int getLength() { return length; }
40: virtual int getWidth() { return width; }
41: virtual void draw() { return width; }
42: private:
43: int width;
44: int length;
45: };
46:
47: void Rectangle::draw()
48: {
49: for (int i = 0; i < length; i++)
50: {
51: for (int j = 0; j < width; j++)
52: std::cout << "x ";
53: std::cout << "\n";
54: }
55: }
56:
57: class Square : public Rectangle
58: {
59: public:
60: Square(int len);
61: Square(int len, int width);
62: ~Square() {}
63: long getPerim() { return 4 * getLength(); }
64: };
65:
66: Square::Square(int newLen):
67: Rectangle(newLen, newLen)
68: {
69:
70: Square::Square(int newLen, int newWidth):
71:   Rectangle(newLen, newWidth)
72: {
73:   if (getLength() != getWidth())
74:     std::cout << "Error, not a square ... a rectangle?\n";
75: }
76:
77: int main()
78: {
79:   int choice;
80:   bool fQuit = false;
81:   Shape * sp;
82:
83:   while (1)
84:   {
85:     std::cout << "(1) Circle (2) Rectangle (3) Square (0) Quit: ";
86:     std::cin >> choice;
87:
88:     switch (choice)
89:     {
90:       case 1:
91:         sp = new Circle(5);
92:         break;
93:       case 2:
94:         sp = new Rectangle(4, 6);
95:         break;
96:       case 3:
97:         sp = new Square(5);
98:         break;
99:      default:
100:        fQuit = true;
101:        break;
102:     }
103:     if (fQuit)
104:       break;
105:
106:     sp->draw();
107:     std::cout << "\n";
108:   }
109:   return 0;
110: }
```

运行此程序时，程序会要求用户一次或多次在创建圆形、矩形或正方形之间进行选择。如果选择 0 而不是图形，则程序退出。运行输出如下：

```
(1) Circle (2) Rectangle (3) Square (0) Quit: 2
x x x x x
x x x x x
x x x x x
x x x x x
x x x x x
(1) Circle (2) Rectangle (3) Square (0) Quit: 3
x x x x x
x x x x x
x x x x x
x x x x x
x x x x x
x x x x x
x x x x x
(1) Circle (2) Rectangle (3) Square (0) Quit: 0
```

在第 3–11 行，声明了 Shape 类。getArea() 和 getPerim() 成员函数返回错误值，而 draw() 不执行任何操作。只有特定类型的图形（如圆形和矩形）可以绘制；作为抽象的图形无法绘制。

Circle 从 Shape 派生并重写了三个虚拟成员函数。请注意，添加 virtual 关键字没有必要，因为这是继承的一部分。但这样做也没有害处，如 Rectangle 类在第 36–41 行所示。

Square 从 Rectangle 派生，同样重写了 getPerim() 成员函数，并继承 Rectangle 中定义的其余函数。

不过，令人担忧的是，可以实例化 Shape 对象，而最好使其不可能。Shape 类仅存在以为从它派生的类提供接口。它是一种抽象数据类型，即 ADT。

抽象数据类型表示一个概念（如图形），而不是一个对象（如圆形）。在 C++ 中，ADT 始终是其他类的基类，不能实例化 ADT。因此，如果将 Shape 设为 ADT，则无法创建 Shape 对象的实例。

## 纯虚函数

C++ 支持使用纯虚函数创建抽象数据类型。纯虚函数是必须在派生类中重写的虚函数。通过将虚函数初始化为 0 来使其成为纯虚函数，如下所示：

```
virtual void draw() = 0;
```

任何包含一个或多个纯虚函数的类都是 ADT，实例化 ADT 类的对象是非法的。尝试这样做会导致编译时错误。在类中放置纯虚函数向类的客户端发出两个信号：

- 不要创建此类的对象；从它派生。
- 确保重写纯虚函数。

任何从 ADT 派生的类都会将纯虚函数作为纯虚函数继承，因此如果要实例化对象，必须重写每个纯虚函数。因此，如果 Rectangle 从 Shape 继承，而 Shape 有三个纯虚函数，则 Rectangle 必须重写所有三个函数，否则它也将成为 ADT。

通过在函数声明后写上 = 0 来将虚函数声明为抽象，如下所示：

```
virtual long getArea() = 0;
```

下面是将 Shape 类重写为抽象数据类型的示例：

```
class Shape
{
public:
    Shape() {}
    virtual ~Shape() {}
    virtual long getArea() = 0;
    virtual long getPerim() = 0;
    virtual void draw() = 0;
private:
};
```

如果将此 Shape 定义替换到清单 18.3 的第 3–11 行，则将无法创建 Shape 类的对象。

## 实现纯虚函数

通常，抽象基类中的纯虚函数永远不会被实现。因为永远不会创建该类型的对象，所以没有提供实现的理由，ADT 纯粹作为派生对象的接口定义来工作。

不过，可以为纯虚函数提供实现。然后，由 ADT 派生的对象可以调用该函数，也许是为了为所有重写函数提供通用功能。

清单 18.4 中的 Shape2 程序将 Shape 定义为 ADT，并为纯虚函数 draw() 提供了实现。Circle 类重写了 draw()（这是必须的），然后链接到基类函数以提供额外功能。

在此示例中，额外功能只是显示一条附加消息。更健壮的图形类可以设置共享绘图机制，也许是设置所有派生类都将使用的窗口。

## 清单 18.4 Shape2.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: class Shape
4: {
```

