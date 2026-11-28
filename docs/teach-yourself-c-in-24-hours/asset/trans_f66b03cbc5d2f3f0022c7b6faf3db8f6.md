

## LISTING 16.6 续

```
5: public:
6: void move() const { std::cout << "Mammal moves one step\n"; }
7: void move(int distance) const
8: {
9: std::cout << "Mammal moves " << distance << " steps\n"; }
10: protected:
11: int age;
12: int weight;
13: };
14:
15: class Dog : public Mammal
16: {
17: public:
18: void move() const { std::cout << "Dog moves 5 steps\n"; }
19: }; // you may receive a warning that you are hiding a function!
20:
21: int main()
22: {
23: Mammal bigAnimal;
24: Dog fido;
25: bigAnimal.move();
26: bigAnimal.move(2);
27: fido.move();
28: // fido.move(10);
29: return 0;
```

Mammal6 程序运行时产生如下输出：

Mammal moves one step
Mammal moves 2 steps
Dog moves 5 steps

这些类中的额外方法和数据已被删除。在第 6-8 行，Mammal 类声明了重载的 move() 方法。在第 17 行，Dog 类重写了无参数的 move() 版本。这些方法在第 24-26 行被调用，输出反映了执行情况。

不过，第 27 行被注释掉了，因为它会导致编译时错误。虽然如果 Dog 类没有重写无参数的 move() 版本，它本可以调用 move(int) 方法，但既然已经重写了，就必须同时重写两个版本才能都使用。这让人想起这样一条规则：如果你提供了任何构造函数，编译器将不再提供默认构造函数。

当你打算重写基类方法时，却忘记包含 const 关键字，从而隐藏了基类方法，这是一个常见错误。该关键字是签名的一部分，省略它会改变签名，从而导致隐藏成员函数而不是重写它。

一些编译器会在第 15–18 行左右给出警告。虽然允许从派生类中隐藏基类成员函数，但这往往是无意中发生的，因此一些编译器会发出警告。

## 调用基类方法

如果你已重写基类方法，仍然可以通过完全限定方法名来调用它。具体做法是写出基类名，后跟两个冒号，然后是方法名。例如：

```
Mammal::move()
```

本来可以将 LISTING 16.6 中的第 27 行改写为可编译的形式：

```
fido.Mammal::move(10);
```

这会显式调用 Mammal 方法。本小时的最后一个项目，即 LISTING 16.7 中的 Mammal7 程序，充分说明了这一思路。

## LISTING 16.7 Mammal17.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6:   void move() const { std::cout << "Mammal moves one step\n"; }
7:   void move(int distance) const
8:   { std::cout << "Mammal moves " << distance << " steps\n"; }
9: protected:
10:   int age;
11:   int weight;
12: };
13:
14: class Dog : public Mammal
15: {
16: public:
17:   void move() const;
18: };
19:
20: void Dog::move() const
21: {
22:   std::cout << "Dog moves ...\n";
23:   Mammal::move(3);
24: }
25:
26: int main()
27: {
28:   Mammal bigAnimal;
29:   Dog fido;
30:   bigAnimal.move(2);
31:   fido.Mammal::move(6);
```

## LISTING 16.7 续

```
32: return 0;
33: }
```

Mammal7 程序运行时产生如下输出：

```
Mammal moves 2 steps
Mammal moves 6 steps
```

在第 28 行，创建了一个名为 bigAnimal 的 Mammal 对象；在第 29 行，创建了一个名为 fido 的 Dog 对象。第 30 行的方法调用会调用 Mammal 的 move() 方法，该方法接受一个整数。

如果你想在 Dog 对象上调用 move(int)，会出现一个问题。Dog 类重写了 move() 方法，但没有对其进行重载，也没有提供接受 int 的版本。通过在第 31 行显式调用基类的 move(int) 方法可以解决这个问题。

## 总结

如果这是你第一次接触类继承，你可能会想知道创建基类和派生类的工作是否值得。决定在一组相关类中将成员变量和函数放在哪里，可能需要一些时间和规划。

做这项工作的原因是，它能让你的类更强大、更可复用。

当你设计好一组相关类后，扩展基类并设计新的派生类会容易得多。你只需关注使新类区别于其父类的地方。

## 问答

- Q. 继承的成员和函数会传递给后续代际吗？如果 Dog 派生自 Mammal，而 Mammal 派生自 Animal，Dog 是否会继承 Animal 的函数和数据？
- A. 是的。随着派生的继续，派生类会继承所有基类中所有函数和数据的总和。
- Q. 派生类可以将公有基类函数设为私有吗？
- A. 可以，并且它在所有后续派生中都将保持私有。
- Q. 君士坦丁堡何时成为伊斯坦布尔？
- A. 土耳其的伊斯坦布尔城在东罗马皇帝狄奥多西二世（408–450 年在位）期间被称为君士坦丁堡。这个名字是为了纪念皇帝君士坦丁大帝，他曾将该城定为罗马帝国的东部首都。

几个世纪后，伊斯坦布尔这个名字也开始被使用，大致意思是“城市”。

土耳其共和国成立后，1930 年通过了一项法律，要求世界各地开始称这座城市为伊斯坦布尔。为了给这个请求加上约束力，土耳其邮政开始拒收寄往君士坦丁堡的包裹。

这次名称更改启发了 1953 年由 Four Lads 演唱的歌曲《伊斯坦布尔（非君士坦丁堡）》，以及 1990 年由 They Might Be Giants 翻唱的版本。

歌曲问道：“君士坦丁堡怎么了？” “那与土耳其人无关。”

## 研习

既然你已经有机会使用继承，现在可以回答几个问题并做几个练习，以巩固你的知识。

## 测验

- 1. 哪个访问关键字将成员变量限制在对象及其派生类中？
- A. public
- B. private
- C. protected
- 2. 在派生类中，构造函数按什么顺序调用？
- A. 按继承向下的顺序
- B. 按继承向上的顺序
- C. 按类在源代码中定义的顺序
- 3. 为什么要在派生类中隐藏基类成员函数？
- A. 为了防止它被使用
- B. 为了调用该函数
- C. 没有理由这样做

## 答案

- 1. C. protected 关键字限制对成员变量和成员函数的访问，以便派生类可以使用它们，但其他类不能。
- 2. A. 首先调用基类构造函数，然后调用派生类构造函数。
- 3. A. 有时派生类的行为与基类不同，以至于某些基类成员函数不再合适。由于并非总是可以修改基类（例如，如果你没有其源代码），这就是应使用的机制。

## 活动

- 1. 在 Mammal6 程序（LISTING 16.6）中，取消注释第 28 行。会发生什么？你需要做什么才能使其工作？
- 2. 修改 Mammal2 程序（LISTING 16.2），使用文本字符串而不是枚举数据类型作为品种。

要查看这些活动的解答，请访问本书网站 http://cplusplus.cadenhead.org。

## 使用多态和派生类

### 本小时你将学到：

- 什么是虚方法
- 如何使用虚析构函数和拷贝构造函数
- 虚方法如何使你能够以多态方式使用基类
- 使用虚方法的代价和风险

## 使用虚方法实现多态

上一小时强调了 Dog 对象是 Mammal 对象这一事实。这意味着 Dog 对象继承了其基类的属性（数据）和能力（成员函数）。在 C++ 中，基类与派生类之间的关系比这更深远。

多态允许将派生对象视为基对象。例如，假设你创建了专门的 Mammal 类型，如 Dog、Cat、Horse 等。它们都派生自 Mammal，而 Mammal 有一些从派生类中提取出来的成员函数。其中一个函数是 speak()，它实现了所有哺乳动物发出噪音的能力。

你希望每个派生类型都能专门化它们的发声方式。狗说 "woof"，猫说 "meow"，等等。每个类都必须能够重写其实现 speak() 方法的方式。

