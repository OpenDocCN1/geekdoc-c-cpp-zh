

```
20:     void wagTail() { std::cout << "Wagging tail ...\n"; }
21:     void speak() const { std::cout << "Woof!\n"; }
22:     void move() const { std::cout << " Dog moves 5 steps ...\n"; }
23: };
24:
25: int main()
26: {
27:     Mammal *pDog = new Dog;
28:     pDog->move();
29:     pDog->speak();
30:     return 0;
31: }
```

Mammal8 显示以下输出：

Mammal constructor ...
Dog constructor ...
Mammal, move one step
Woof!

在第 9 行，Mammal 提供了一个名为 speak() 的虚方法。类的设计者由此表明，她预期这个类最终将成为另一个类的基类。派生类可能会想要重写此函数。

在第 27 行，创建了一个指向 Mammal 的指针 pDog，但它被赋予了一个新 Dog 对象的地址。因为 Dog 是一种 Mammal，这是一个合法的赋值。然后使用该指针调用 move() 函数。因为编译器只知道 pDog 是一个 Mammal，所以它查看 Mammal 对象来查找 move() 函数。

在第 29 行，指针随后调用 speak() 函数。因为 speak() 是虚函数，所以会调用在 Dog 中重写的 speak() 函数。

就调用函数所知，它持有一个 Mammal 指针，但这里调用了 Dog 的一个函数。事实上，如果你有一个指向 Mammal 的指针数组，每个指针都指向 Mammal 的一个子类，你可以逐个调用它们，并且会调用正确的函数。Mammal9 程序（清单 17.2）说明了这一想法。

## 清单 17.2 Mammal9.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Mammal
4: {
5:   public:
6:     Mammal():age(1) { }
7:     ~Mammal() { }
8:     virtual void speak() const { std::cout << "Mammal speak!\n"; }
9:   protected:
10:    int age;
11: };
```

## 清单 17.2 续

```
12:
13: class Dog : public Mammal
14: {
15: public:
16: void speak() const { std::cout << "Woof!\n"; }
17: };
18:
19: class Cat : public Mammal
20: {
21: public:
22: void speak() const { std::cout << "Meow!\n"; }
23: };
24:
25: class Horse : public Mammal
26: {
27: public:
28: void speak() const { std::cout << "Whinny!\n"; }
29: };
30:
31: class Pig : public Mammal
32: {
33: public:
34: void speak() const { std::cout << "Oink!\n"; }
35: };
36:
37: int main()
38: {
39: Mammal* array[5];
40: Mammal* ptr;
41: int choice, i;
42: for (i = 0; i < 5; i++)
43: {
44: std::cout << "(1) dog (2) cat (3) horse (4) pig : ";
45: std::cin >> choice;
46: switch (choice)
47: {
48: case 1:
49: ptr = new Dog;
50: break;
51: case 2:
52: ptr = new Cat;
53: break;
54: case 3:
55: ptr = new Horse;
56: break;
57: case 4:
58: ptr = new Pig;
59: break;
60: default:
61: ptr = new Mammal;
62: break;
63: }
64: array[i] = ptr;
65: }
66: }
67: for (i=0; i < 5; i++)
68: {
69: array[i]->speak();
70:     return 0;
71: }
```

以下是 Mammal9 的示例输出：

```
(1) dog (2) cat (0) quit: 1
Woof!
Mammal speak!
(1) dog (2) cat (0) quit: 2
Meow!
Woof!
Meow!
Mammal speak!
(1) dog (2) cat (0) quit: 0
```

这个精简的程序为每个类提供了最基本的功能，以最纯粹的形式说明了虚成员函数。声明了四个类（Dog、Cat、Horse 和 Pig），它们都派生自 Mammal。

在第 8 行，Mammal 的 speak() 函数被声明为虚函数。在第 16、22、28 和 34 行，四个派生类重写了 speak() 的实现。

系统提示用户选择要创建的对象，指针在第 42-65 行被添加到数组中。

> 请注意，在编译时不可能知道将创建哪些对象，因此也不知道将调用哪些 speak() 方法。指针 ptr 在运行时绑定到其对象。这称为晚期绑定，有时也称为运行时绑定，与静态绑定（或编译时绑定）相对。

### 顺便说一句

## 虚成员函数的工作原理

当创建派生对象（例如 Dog 对象）时，首先调用基类的构造函数，然后调用派生类的构造函数。图 17.1 显示了 Dog 对象创建后的样子。请注意，对象的 Mammal 部分在内存中与 Dog 部分是连续的。

![](img/e7bbad32a33e10911531153662a0ffc4_259_0.png)

图 17.1 创建后的 Dog 对象。

当在对象中创建虚函数时，对象必须跟踪该函数。许多编译器构建一个虚函数表，称为 v-table。每种类型都保留一张这样的表，该类型的每个对象都保留一个虚表指针（称为 vptr 或 v-指针），它指向该表。

尽管实现方式各异，但所有编译器都必须完成同样的事情，因此这个描述不会太错。

每个对象的 vptr 指向 v-table，而 v-table 反过来又有指向每个虚成员函数的指针。当 Dog 的 Mammal 部分被创建时，vptr 被初始化为指向 Mammal 的虚方法，如图 17.2 所示。

当调用 Dog 构造函数并将此对象的 Dog 部分添加时，vptr 会被调整为指向 Dog 对象中的虚函数重写（如果有），如图 17.3 所示。

当使用指向 Mammal 的指针时，vptr 将继续根据对象的实际类型指向正确的函数。因此，当调用 speak() 时，会调用正确的函数。

![](img/e7bbad32a33e10911531153662a0ffc4_260_0.png)

![](img/e7bbad32a33e10911531153662a0ffc4_260_1.png)

## 无法直接访问

如果 Dog 对象有一个名为 wagTail() 的成员函数，而该函数不在 Mammal 类中，你就不能使用指向 Mammal 的指针来访问该函数（除非将其强制转换为指向 Dog 的指针）。因为 wagTail() 不是虚函数，也不在 Mammal 对象中，所以如果没有 Dog 对象或 Dog 指针，你就无法访问它。

虽然你可以将 Mammal 指针转换为 Dog 指针，但通常有更好、更安全的方法来调用 wagTail() 方法。C++ 不鼓励显式强制转换，因为它们容易出错。当在 Hour 18“利用高级多态”中介绍多重继承，以及在 Hour 24“处理异常和错误处理”中介绍模板时，将深入讨论这个主题。

## 对象切割

请注意，虚函数机制仅作用于指针和引用。按值传递对象不会启用虚成员函数的调用。清单 17.3 中的 Mammal10 程序说明了这一问题。

## 清单 17.3 Mammal10.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Mammal
4: {
5: public:
6:   Mammal():age(1) { }
7:   virtual ~Mammal() { }
8:   virtual void speak() const { std::cout << "Mammal speak!\n"; }
9: protected:
10:   int age;
11: };
12:
13: class Dog : public Mammal
14: {
15: public:
16:   void speak() const { std::cout << "Woof!\n"; }
17: };
18:
19: class Cat : public Mammal
20: {
21: public:
22:   void speak() const { std::cout << "Meow!\n"; }
23: };
24:
25: void valueFunction(Mammal);
26: void ptrFunction(Mammal*);
27: void refFunction(Mammal&);
28:
29: int main()
30: {
31:   Mammal *ptr=0;
32:   int choice;
33:   while (1)
34:   {
35:     bool quit = false;
36:     std::cout << "(1) dog (2) cat (0) quit: ";
37:     std::cin >> choice;
38:     switch (choice)
39: {
```

## 清单 17.3 续

```
40: case 0:
41: fQuit = true;
42: break;
43: case 1:
44: ptr = new Dog;
45: break;
46: case 2:
47: ptr = new Cat;
48: break;
49: default:
50: ptr = new Mammal;
51: break;
52: }
53: if (fQuit)
54: {
55: break;
56: }
57: ptrFunction(ptr);
58: refFunction(*ptr);
59: valueFunction(*ptr);
60: }
61: return 0;
62: }
63:
64: void valueFunction(Mammal mammalValue) // This function is called last
65: {
66: mammalValue.speak();
67: }
68:
69: void ptrFunction (Mammal *pMammal)
70: {
71: pMammal->speak();
72: }
73:
74: void refFunction (Mammal &rMammal)
75: {
76: rMammal.speak();
77: }
```

以下是示例运行及其对应的输出：

```
(1) dog (2) cat (0) quit: 1
Woof!
Mammal speak!
(1) dog (2) cat (0) quit: 2
Meow!
Woof!
Meow!
Mammal speak!
(1) dog (2) cat (0) quit: 0
```

在第 3-23 行，声明了 Mammal、Dog 和 Cat 类的精简版本。声明了三个函数：ptrFunction()、refFunction() 和 valueFunction()。它们分别接受一个指向 Mammal 的指针、一个 Mammal 引用和一个

