

## 清单 18.4 续

```cpp
5: public:
6: Shape() {}
7: virtual ~Shape() {}
8: virtual long getArea() = 0;
9: virtual long getPerim() = 0;
10: virtual void draw() = 0;
11: private:
12: };
13:
14: void Shape::draw()
15: {
16:  std::cout << "Abstract drawing mechanism!\n";
17: }
18:
19: class Circle : public Shape
20: {
21: public:
22: Circle(int newRadius):radius(newRadius) {}
23: ~Circle() {}
24: long getArea() { return 3 * radius * radius; }
25: long getPerim() { return 9 * radius; }
26: void draw();
27: private:
28: int radius;
29: int circumference;
30: };
31:
32: void Circle::draw()
33: {
34:  std::cout << "Circle drawing routine here!\n";
35:  Shape::draw();
36: }
37:
38: class Rectangle : public Shape
39: {
40: public:
41: Rectangle(int newLen, int newWidth):
42:  length(newLen), width(newWidth) {}
43: virtual ~Rectangle() {}
44: long getArea() { return length * width; }
45: long getPerim() { return 2 * length + 2 * width; }
46: virtual int getLength() { return length; }
47: virtual int getWidth() { return width; }
48: void draw();
49: private:
50: int width;
51: int length;
52: };
53:
54: void Rectangle::draw()
55: {
56:  for (int i = 0; i < length; i++)
57:  {
58:   for (int j = 0; j < width; j++)
59:   std::cout << "x ";
60:  }
61:  std::cout << "\n";
62: }
63:     Shape::draw();
64: }
65:
66: class Square : public Rectangle
67: {
68: public:
69:     Square(int len);
70:     Square(int len, int width);
71:     ~Square() {}
72:     long getPerim() { return 4 * getLength(); }
73: };
74:
75: Square::Square(int newLen):
76:     Rectangle(newLen, newLen)
77: {
78:
79: Square::Square(int newLen, int newWidth):
80:     Rectangle(newLen, newWidth)
81: {
82:     if (getLength() != getWidth())
83:         std::cout << "Error, not a square ... a rectangle?\n";
84: }
85:
86: int main()
87: {
88:     int choice;
89:     bool fQuit = false;
90:     Shape * sp;
91:
92:     while (1)
93:     {
94:         std::cout << "(1) Circle (2) Rectangle (3) Square (0) Quit : ";
95:         std::cin >> choice;
96:
97:         switch (choice)
98:         {
99:             case 1:
100:                sp = new Circle(5);
101:                break;
102:            case 2:
103:                sp = new Rectangle(4, 6);
104:                break;
105:            case 3:
106:                sp = new Square(5);
107:                break;
108:            default:
109:                fQuit = true;
110:                break;
111:            }
112:            if (fQuit)
113:                break;
114:            sp->draw();
115:            std::cout << "\n";
116:        }
117:        return 0;
118: }
```

再次，系统会询问用户要创建哪种形状。以下是示例输出：

```
(1) Circle (2) Rectangle (3) Square (0) Quit: 2
x x x x x
x x x x x
x x x x x
x x x x x
x x x x x
Abstract drawing mechanism!
(1) Circle (2) Rectangle (3) Square (0) Quit: 3
(1) Circle
x x x x
x x x x
x x x x
x x x x
x x x x
Abstract drawing mechanism!
(1) Circle (2) Rectangle (3) Square (0) Quit: 0
```

在第 3–12 行，声明了抽象数据类型 Shape，其所有三个访问器均声明为纯虚函数。请注意，这并非必要。只要其中任何一个被声明为纯虚函数，该类就会成为 ADT。

getArea() 和 getPerim() 方法未实现，但 draw() 已实现。Circle 和 Rectangle 都重写了 draw()，并且都会调用基类成员函数，利用基类中的共享功能。

## 抽象的复杂层次结构

有时，您会从其他 ADT 派生 ADT。您可能希望将某些派生的纯虚函数设为非纯，而保留其他函数为纯虚函数。

如果您创建 Animal 类，可以将 eat()、sleep()、move() 和 reproduce() 设为纯虚函数。也许您会从 Animal 派生 Mammal 和 Fish。

经过考察，您决定每种 Mammal 的繁殖方式相同，因此将 Mammal::reproduce() 设为非纯，但将 eat()、sleep() 和 move() 保留为纯虚函数。

从 Mammal 派生 Dog，Dog 必须重写并实现剩下的三个纯虚函数，以便可以创建 Dog 类型的对象。

作为类设计者，您要表达的是：无法实例化 Animal 或 Mammal 对象，但所有 Mammal 对象都可以继承提供的 reproduce() 方法而无需重写它。

Listing 18.5 中的 Animal 类以这些类的精简实现说明了这种技术。

## 清单 18.5 Animal.cpp 的完整文本

```cpp
1: #include <iostream>
2:
3: enum COLOR { Red, Green, Blue, Yellow, White, Black, Brown };
4: class Animal // common base to both horse and bird
5: {
6: public:
7: Animal(int);
8: virtual ~Animal() { std::cout << "Animal destructor ...\n"; }
9: virtual int getAge() const { return age; }
10: virtual void setAge(int newAge) { age = newAge; }
11: virtual void sleep() const = 0;
12: virtual void eat() const = 0;
13: virtual void reproduce() const = 0;
14: virtual void move() const = 0;
15: virtual void speak() const = 0;
16: private:
17: int age;
18: };
19:
20: Animal::Animal(int newAge):
21: age(newAge)
22: {
23: std::cout << "Animal constructor ...\n";
24: }
25:
26: class Mammal : public Animal
27: {
28: private:
29: Mammal(int newAge):Animal(newAge)
30: { std::cout << "Mammal constructor ...\n"; }
31: virtual ~Mammal() { std::cout << "Mammal destructor ...\n"; }
32: virtual void reproduce() const
33: { std::cout << "Mammal reproduction depicted ...\n"; }
34: };
35:
36: class Fish : public Animal
37: {
38: public:
39: Fish(int newAge):Animal(newAge)
40: { std::cout << "Fish constructor ...\n"; }
41: virtual ~Fish() { std::cout << "Fish destructor ...\n"; }
42: virtual void sleep() const
43: { std::cout << "Fish snoring ...\n"; }
44: virtual void eat() const
45: { std::cout << "Fish feeding ...\n"; }
46: virtual void reproduce() const
47: { std::cout << "Fish laying eggs ...\n"; }
48: virtual void move() const
49: { std::cout << "Fish swimming ...\n"; }
50: virtual void speak() const {}
51: };
52:
53: class Horse : public Mammal
54: {
```

## 清单 18.5 续

```cpp
57: public:
58: Horse(int newAge, COLOR newColor):
59: Mammal(newAge), color(newColor)
60: { std::cout << "Horse constructor ...\n"; }
61: virtual ~Horse() { std::cout << " Horse destructor ...\n"; }
62: virtual void speak() const
63: { std::cout << "Whinny!\n"; }
64: virtual COLOR getColor() const
65: { return color; }
66: virtual void sleep() const
67: { std::cout << "Horse snoring ...\n"; }
68: virtual void eat() const
69: { std::cout << "Horse feeding ...\n"; }
70: virtual void move() const
71: { std::cout << "Horse running ...\n"; }
72: protected:
73: COLOR color;
74: };
75: class Dog : public Mammal
76: {
77: public:
78: Dog(int newAge, COLOR newColor ):
79: Mammal(newAge), color(newColor)
80: { std::cout << "Dog constructor ...\n"; }
81: virtual ~Dog()
82: { std::cout << "Dog destructor ...\n"; }
83: virtual void speak() const
84: { std::cout << "Whoof!\n"; }
85: virtual void sleep() const
86: { std::cout << "Dog snoring ...\n"; }
87: virtual void eat() const
88: { std::cout << "Dog eating ...\n"; }
89: virtual void move() const
90: { std::cout << "Dog running...\n"; }
91: virtual void reproduce() const
92: { std::cout << "Dogs reproducing ...\n"; }
93: protected:
94: COLOR color;
95: };
96: int main()
97: {
98: Animal *pAnimal = 0;
99: int choice;
100: bool fQuit = false;
101: while (1)
102: {
103: std::cout << "(1) Dog (2) Horse (3) Fish (0) Quit: ";
104: std::cin >> choice;
105: switch (choice)
106: {
107: case 1:
108: pAnimal = new Dog(5, Brown);
116:         break;
117:         case 2:
118:             pAnimal = new Horse(4, Black);
119:             break;
120:         case 3:
121:             pAnimal = new Fish(5);
122:             break;
123:         default:
124:             fQuit = true;
125:             break;
126:         }
127:         if (fQuit)
128:             break;
129:
130:         pAnimal->speak();
131:         pAnimal->eat();
132:         pAnimal->reproduce();
133:         pAnimal->move();
134:         pAnimal->sleep();
135:         delete pAnimal;
136:         std::cout << "\n";
137:     }
138:     return 0;
139: }
```

运行该程序的示例输出如下：

```
(1) Dog (2) Horse (3) Bird (0) Quit: 1
Animal constructor ...
Mammal constructor ...
Dog constructor ...
Woof!
Dog eating ...
Dog reproducing ...
Dog running ...
Dog snoring ...
Dog destructor ...
Mammal destructor ...
Animal destructor ...
(1) Dog (2) Horse (3) Bird (0) Quit: 0
```

在第 5–19 行，声明了抽象数据类型 Animal。Animal 具有针对年龄的非纯虚访问器，所有 Animal 对象共享这些访问器。它有五个纯虚函数：sleep()、eat()、reproduce()、move() 和 speak()。

Mammal 从 Animal 派生，在第 27–35 行声明。它不添加任何数据。不过，它重写了 reproduce()，为所有 Mammal 对象提供了一种通用的繁殖形式。Fish 必须重写 reproduce()，因为 Fish 直接从 Animal 派生，无法利用 Mammal 的繁殖方式。

Mammal 类不再需要重写 reproduce() 函数，但如果愿意，可以自由重写（如 Dog 在第 94–95 行所做的那样）。Fish、Horse 和 Dog 都重写了剩余的纯虚函数，以便可以实例化其类型的对象。

