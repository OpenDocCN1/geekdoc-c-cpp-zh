
## 清单 20.6 续

```
23:     case 1:
24:         pFuncArray[i] = getVals;
25:         break;
26:     case 2:
27:         pFuncArray[i] = square;
28:         break;
29:     case 3:
30:         pFuncArray[i] = cube;
31:         break;
32:     case 4:
33:         pFuncArray[i] = swap;
34:         break;
35:     default:
36:         pFuncArray[i] = 0;
37:     }
38: }
39:
40:     for (i = 0; i < maxArray; i++)
41:     {
42:         pFuncArray[i](valOne, valTwo);
43:         printVals(valOne, valTwo);
44:     }
45:     return 0;
46: }
47:
48: void printVals(int x, int y)
49: {
50:     {
51:         std::cout << "x: " << x << " y: " << y << "\n";
52:     }
53: void square(int &rX, int &rY)
54: {
55:     rX *= rX;
56:     rY *= rY;
57: }
58: void cube(int &rX, int &rY)
59: {
60:     int tmp;
61:
62:     tmp = rX;
63:     rX *= rX;
64:     rX = rX * tmp;
65:
66:     tmp = rY;
67:     rY *= rY;
68:     rY = rY * tmp;
69: }
70:
71: void swap(int &rX, int &rY)
72: {
73:     int temp;
74:
75:     temp = rX;
76:     rX = rY;
77:     rY = temp;
78: }
79:
80: void getVals(int &rValOne, int &rValTwo)
```

```
81: {
82:   std::cout << "New value for valOne: ";
83:   std::cin >> rValOne;
84:   std::cout << "New value for valTwo: ";
85:   std::cin >> rValTwo;
86: }
```

以下是使用五个用户选项的示例输出：
(1) Change Values (2) Square (3) Cube (4) Swap: 1
(1) Change Values (2) Square (3) Cube (4) Swap: 2
(1) Change Values (2) Square (3) Cube (4) Swap: 3
(1) Change Values (2) Square (3) Cube (4) Swap: 4
(1) Change Values (2) Square (3) Cube (4) Swap: 2
New Value for valOne: 2
New Value for valTwo: 3
x: 2 y: 3
x: 4 y: 9
x: 64 y: 729
x: 729 y: 64
x: 531441 y: 4096

在第 16 行开始的 for 循环中，用户被要求选择要调用的函数。
数组的每个成员都被分配了相应函数的地址。在 40–44 行的循环中，每个函数依次被调用。第 42 行执行存储在 pFuncArray 数组中的地址所对应的函数。每次调用后都会显示结果。

如书中开头所述，这些项目不防范无效的用户输入。如果在 ArrayFunction 程序中选择了 1、2、3 或 4 以外的值，它会尝试在第 36 行调用一个未定义的函数，并因错误而失败。

## 将函数指针传递给其他函数

函数指针（以及函数指针数组）可以传递给其他函数，这些函数可以采取行动，然后使用指针调用正确的函数。

例如，你可以通过将所选函数指针传递给 main() 之外的另一个函数来改进 ArrayFunction 程序，该函数将显示值、调用函数，然后再次显示它们。FunctionPasser 程序（清单 20.7）展示了如何做到这一点。

## 清单 20.7 FunctionPasser.cpp 的完整文本

```
1: #include <iostream>
2: void square(int&, int&);
3: void cube(int&, int&);
4: void swap(int&, int&);
5: void getVals(int&, int&);
6: void printVals(void (*)(int&, int&), int&, int&);
7: int main()
8: {
9:   int valOne=1, valTwo=2;
10: int choice;
11: bool fQuit = false;
12: void (*pFunc)(int&, int&);
13: while (fQuit == false)
14: {
15:   std::cout << "(0) Quit (1) Change Values "
16:   << " (2) Square (3) Cube (4) Swap: ";
17:   std::cin >> choice;
18:   switch (choice)
19:   {
20:   case 1:
21:     pFunc = getVals;
22:     break;
23:   case 2:
24:     pFunc = square;
25:     break;
26:   case 3:
27:     pFunc = cube;
28:     break;
29:   case 4:
30:     pFunc = swap;
31:     break;
32:   default:
33:     fQuit = true;
34:     break;
35:   }
36:   if (fQuit == true)
37:     break;
38:   printVals(pFunc, valOne, valTwo);
39: }
40: return 0;
41: }
42: void printVals(void (*pFunc)(int&, int&), int& x, int& y)
43: {
44:   std::cout << "x: " << x << " y: " << y << "\n";
45:   pFunc(x, y);
46:   std::cout << "x: " << x << " y: " << y << "\n";
47: }
54: void square(int &x, int &y)
55: {
```

```
57: rX *= rX;
58: rY *= rY;
59: }

60: void cube(int &rX, int &rY)
61: {
62: int tmp;
63:
64: tmp = rX;
65: rX *= rX;
66: rX = rX * tmp;
67:
68: tmp = rY;
69: rY *= rY;
70: rY = rY * tmp;
71: }

72:
73: void swap(int &rX, int &rY)
74: {
75: int temp;
76: temp = rX;
77: rX = rY;
78: rY = temp;
79: }

80:
81: void getVals(int &rValOne, int &rValTwo)
82: {
83: std::cout << "New value for valOne: ";
84: std::cin >> rValOne;
85: std::cout << "New value for valTwo: ";
86: std::cin >> rValTwo;
87: }
```

以下是程序的示例运行：

```
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 1
x: 1 y:2
New value for valOne: 2
New value for valTwo: 3
x: 2 y:3
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 3
x: 2 y:3
x: 8 y: 27
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 2
x: 8 y: 27
x: 64 y:729
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 4
x: 64 y:729
x:729 y:64
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
```

在第 15 行，pFunc 被声明为指向返回 void 且接受两个参数（均为整数引用）的函数的指针。在第 7 行，printVals 被声明为接受三个参数的函数。第一个参数是指向返回 void 但接受两个整数引用参数的函数的指针，而 printVals 的第二个和第三个参数是整数引用。用户再次被提示要调用哪些函数，然后在第 42 行调用 printVals。

使用 typedef 有一种更易读的编写方式。

## 将 typedef 与函数指针一起使用

FunctionPasser 程序中的构造 void (*)(int&, int&) 即使是最好的情况也很笨拙。你可以使用 typedef 来简化这一点，通过声明一个名为 VPF 的类型作为指向返回 void 且接受两个整数引用的函数的指针：

```
typedef void (*VPF)(int&, int&);
```

pFunc 变量被声明为 VPF 类型：

```
VPF pFunc;
```

成员函数 printVals() 被声明为接受三个参数，一个 VPF 和两个整数引用：

```
void printVals(VPF pFunc, int& x, int& y)
```

请记住，typedef 创建一个同义词；唯一的区别是可读性。

## 成员函数指针

到目前为止，你创建的所有函数指针都是针对一般非类函数的。也可以创建指向类成员函数的指针。

要创建指向成员函数的指针，请使用与函数指针相同的语法，但包括类名和作用域运算符 (::)。因此，如果 pFunc 指向类 Shape 的成员函数，该函数接受两个整数并返回 void，则 pFunc 的声明如下：

```
void (Shape::*pFunc)(int, int);
```

成员函数指针的使用方式与函数指针完全相同，只不过它们需要一个正确类的对象来调用它们。清单 20.8 中的 MemberPointer 程序说明了成员函数指针的用法。

## 清单 20.8 MemberPointer.cpp 的完整文本

```
1: #include <iostream>
2:
3: enum BOOL {FALSE, TRUE};
4:
5: class Mammal
6: {
7: public:
8: Mammal():age(1) { }
9: virtual ~Mammal() { }
10: virtual void speak() const = 0;
11: virtual void move() const = 0;
12: protected:
13: int age;
14: };
15:
16: class Dog : public Mammal
17: {
18: public:
19: void speak() const { std::cout << "Woof!\n"; }
20: void move() const { std::cout << "Walking to heel ...\n"; }
21: };
22:
23: class Cat : public Mammal
24: {
25: public:
26: void speak() const { std::cout << "Meow!\n"; }
27: void move() const { std::cout << "Slinking...\n"; }
28: };
29:
30: class Horse : public Mammal
31: {
32: public:
33: void speak() const { std::cout << "Winnie!\n"; }
34: void move() const { std::cout << "Galloping ...\n"; }
35: };
36:
37: int main()
38: {
39: void (Mammal::*pFunc)() const = 0;
40: Mammal* ptr = 0;
41: int animal;
42: int method;
43: bool fQuit = false;
44:
45: while (fQuit == false)
46: {
47: std::cout << "(0) Quit (1) Dog (2) Cat (3) Horse: ";
48: std::cin >> animal;
49: switch (animal)
50: {
51:case 1:
52:ptr = new Dog;
53:break;
54:case 2:
55:ptr = new Cat;
```
