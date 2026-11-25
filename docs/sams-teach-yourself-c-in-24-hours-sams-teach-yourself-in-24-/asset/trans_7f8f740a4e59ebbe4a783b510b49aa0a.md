

## 测验

- 1. 使用重载函数时，编译器如何知道调用哪个版本？
  - A. 函数的名称
  - B. 函数的参数数量和类型
  - C. 函数的返回类型

- 2. 可以将默认参数与重载函数一起使用吗？
  - A. 可以
  - B. 不可以
  - C. 我不需要这种压力；我考试成绩不好。

- 3. 在析构函数中销毁指针时，为了安全，应该给指针赋予什么值？
  - A. NULL
  - B. 0
  - C. 以上两者皆可

## 答案

1. B. 编译器忽略名称和返回类型。只有名称、参数数量和参数类型才重要。

2. A. 当然可以，只要函数各版本之间的参数数量和类型保持唯一（因为编译器正是依据此来确定调用哪个函数）。

3. C. 将其设置为 NULL 或 0 的效果相同，这会使其成为一个空指针。

## 活动

- 1. 修改 Rectangle 程序，创建另一个带有两个整数参数（包含默认值）的 drawShape() 方法。

- 2. 修改 DeepCopy 程序，在更改 wichita 的速度后更改 dallas 的速度。对 dallas 的更改会影响 wichita 吗？你已经看到，更改 wichita 不会影响 dallas。

要查看这些活动的解答，请访问本书网站 http://cplusplus.com/cadenhead.org。

## 使用运算符重载

### 本小时你将学到：

- 如何在成员函数中重载运算符
- 如何重载赋值运算符以管理内存
- 如何支持带有动态分配变量的类

### 运算符重载

C++ 中的内置类型可使用诸如加法（+）和乘法（*）之类的运算符，从而轻松在表达式中使用这些类型：

```
int x = 17, y = 12, z;
z = x + (y + 5);
```

当表达式中出现 * 和 + 运算符时，C++ 编译器知道要对整数进行乘法和加法运算。上述代码先给 y 加上 5，然后将结果乘以 x。整数 z 被赋值为 289。

一个类可以通过 multiply() 和 add() 成员函数提供相同的功能，但语法要复杂得多。下面是一个表示整数并执行与上述示例相同工作的 Function 类的代码片段：

```
Number x(17);
Number y(12);
Number z, temp;
temp = y.add(5);
z = x.multiply(temp);
```

这段代码给 y 加上 5，然后将结果乘以 x。结果仍然是 289。

如你所见，代码更长、更复杂。为了更简单的方法，类可以使用一种称为运算符重载的技术，通过运算符来操作。

运算符重载定义了当特定运算符与类的对象一起使用时会发生什么。C++ 中几乎所有运算符都可以重载。

使用运算符编写的表达式更易于阅读和理解。

作为对运算符重载的初步探索，清单 15.1 中的 Counter 程序创建了一个同名类。Counter 对象将用于计数、循环以及其他需要对数字进行递增、递减或监控的任务。

### 清单 15.1 Counter.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Counter
4: {
5: public:
6: Counter();
7: ~Counter() {}
8: int getValue() const { return value; }
9: void setValue(int x) { value = x; }
10:
11: private:
12: int value;
13: };
14:
15: Counter::Counter():
16: value(0)
17: {}
18:
19: int main()
20: {
21: Counter c;
22: std::cout << "The value of c is " << c.getValue()
23:<< '\n';
24: return 0;
25: }
```

这个简单的程序创建一个计数器并显示其当前值：

The value of c is 0

目前来说，这相当平淡无奇。该类在第 3–13 行定义，只有一个名为 value 的 int 成员变量。默认构造函数在第 6 行声明，在第 15–17 行实现，它将成员变量初始化为 0。

与内置 int 不同，Counter 对象不能使用运算符进行递增、递减、加法、赋值或其他操作。它也无法轻松显示其值。

以下各节将解决这些不足之处。

### 编写递增方法

运算符重载提供了用户定义类（如 Counter）中原本缺失的功能。当你为类实现一个运算符时，就称为重载了该运算符。

在类中重载运算符最常见的方法是使用成员函数。函数声明采用以下形式：

```
ReturnType operatorSymbol(parameter)
{
 // body of overloaded member function
}
```

函数名是 operator 加上正在定义的运算符，例如 + 或 ++。returnType 是函数的返回类型，参数列表包含零个、一个或两个参数（取决于运算符）。

清单 15.2 中的 Counter2 程序说明了如何重载递增运算符 ++。

### 清单 15.2 Counter2.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Counter
4: {
5: public:
6: Counter();
7: ~Counter(){}
8: int getValue() const { return value; }
9: void setValue(int x) { value = x; }
10: void increment() { ++value; }
11: const Counter& operator++();
12:
13: private:
14: int value;
15: };
16:
17: Counter::Counter():
18: value(0)
19: {}
20:
21: const Counter& Counter::operator++()
22: {
23:  ++value;
24:  return *this;
25: }
26:
27: int main()
28: {
29:   Counter c;
30:   std::cout << "The value of c is " << c.getValue()
31:            << '\n';
32:   c.increment();
33:   std::cout << "The value of c is " << c.getValue()
34:            << '\n';
35:   ++c;
36:   std::cout << "The value of c is " << c.getValue()
37:            << '\n';
38:   Counter a = ++c;
39:   std::cout << "The value of a: " << a.getValue();
40:   std::cout << " and c: " << c.getValue() << '\n';
41:   return 0;
42: }
```

该程序多次递增 Counter 对象并创建第二个对象，显示各值：

```
The value of c is 0
The value of c is 1
The value of c is 2
The value of c is 2
The value of a: 3 and c: 3
```

在第 35 行，你可以看到递增运算符作用于 Counter 类的一个对象：

```
++c;
```

编译器将其解释为对第 21–25 行所示的 operator++ 实现的调用。这个成员函数递增成员变量 value，然后解引用 this 指针以返回当前对象。因为它返回当前对象，所以可以在第 38 行将其赋值给变量 a。

如果 Counter 对象分配了内存，那么重写拷贝构造函数就很重要。在这种情况下，默认拷贝构造函数工作正常。

请注意，返回的值是一个 Counter 引用，从而避免创建额外的临时对象。它是 const 引用，因为使用该对象的函数不会更改其值。

### 重载后缀运算符

前面的项目使用了 ++ 递增运算符的前缀版本，这引发了如何重载后缀运算符的问题。前缀和后缀运算符都是 ++，因此重载成员函数的名称无法用于区分两者。

处理此问题并重载后缀运算符的方法是，将一个 int 变量作为 operator++() 成员函数的唯一参数。该整数不会被使用；它只是一个信号，表明该函数定义了后缀运算符。

如前几小时所学，前缀运算符在表达式中返回值之前更改变量的值。后缀运算符在递增或递减之前返回值。

要做到这一点，在重载成员函数中，必须创建一个临时对象来保存原始值，同时递增原始对象的值。返回临时对象，因为后缀运算符需要原始值，而不是递增后的值。

临时对象必须按值返回，而不是按引用返回。否则，它将在函数返回后立即超出作用域。

清单 15.3 中的 Counter3 程序演示了如何重载前缀和后缀运算符。

### 清单 15.3 Counter3.cpp 的完整文本

```
1: #include <iostream>
2:
3: class Counter
4: {
5: public:
6: Counter();
7: ~Counter() {}
8: int getValue() const { return value; }
9: void setValue(int x) { value = x; }
10: const Counter& operator++(); // prefix
11: const Counter operator++(int); // postfix
12:
13: private:
14: int value;
15: };
16:
17: Counter::Counter():
18: value(0)
19: {
20: }
21: const Counter& Counter::operator++() // prefix
22: {
```

