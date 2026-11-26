

```
// Function that takes a Human as a parameter
void DoSomething(Human person)
{
    cout << "Human sent did something" << endl;
    return;
}
```

这个构造函数允许转换：

```
Human kid(10); // convert integer into a Human
DoSomething(kid);
DoSomething(5); // implicitly convert the integer to Human!
```

那么，为什么这一行可以工作？编译器知道类 Human 支持一个接受整数的构造函数，并为你执行隐式转换：它使用你提供的整数创建一个 Human 类型的对象，并将其作为参数传递给函数。

要避免隐式转换，在声明构造函数时使用关键字 explicit：

```
class Human
{
    int age;
public:
    explicit Human(int humansAge) : age(humansAge) {}
};
```

使用 explicit 不是必须的，但在许多情况下这是良好的编程实践。清单 9.12 演示了一个不允许隐式转换的类 Human 版本。

### 输入

## 清单 9.12 使用关键字 explicit 阻止无意的隐式转换

```
0: #include<iostream>
1: using namespace std;
2:
3: class Human
4: {
5:     int age;
6: public:
7:     // explicit constructor blocks implicit conversions
8:     explicit Human(int humansAge) : age(humansAge) {}
9:     };
10:
11: void DoSomething(Human person)
12: {
13: cout << "Human did something" << endl;
14: return;
15: }
16:
17: int main()
18: {
19: Human kid(10); // explicit conversion is OK
20: Human anotherKid = Human(11); // explicit, OK
21: DoSomething(kid); // OK
22:
23: // Human anotherKid2 = 11; // error: implicit conversion not OK
24: // DoSomething(10); // implicit conversion, not OK
25:
26: return 0;
27: }
```

### 输出

Human did something

### 分析

对输出没有贡献的代码行与有贡献的代码行同样重要。main() 函数（第 17 至 27 行）展示了类 Human 的多种对象实例化形式，该类在第 8 行声明了带有 explicit 构造函数。能够编译通过的行是显式转换的尝试，其中 int 被用于实例化一个 Human。第 23 行和第 24 行涉及隐式转换的变体。这些行被注释掉了，当你删除第 8 行中的关键字 explicit 时，它们才能编译通过。因此，这个示例演示了关键字 explicit 如何防止隐式转换。

### 提示

隐式转换的问题以及使用关键字 explicit 避免它们的方法也适用于运算符。在 Lesson 12 中编程转换运算符时，请记住 explicit 的用法。

## this 指针

this 是一个保留关键字，适用于类的作用域内，并包含对象的地址。换句话说，this 的值就是对象。这是 C++ 中的一个重要概念。在类成员方法中，当你调用另一个成员方法时，编译器会将 this 指针作为隐式的不可见参数在函数调用中发送：

```
class Human
{
private:
void Talk(string statement)
{
    cout << statement;
}

public:
void IntroduceSelf()
{
    Talk("Bla bla"); // same as Talk(this, "Bla Bla")
}
};
```

这里你看到的是方法 `IntroduceSelf()` 使用私有成员 `Talk()` 在屏幕上打印一条语句。实际上，编译器在调用 `Talk` 时嵌入了 `this` 指针，其调用形式为 `Talk(this, "Bla bla")`。

从编程角度来看，`this` 没有太多应用场景，除非在通常可选的情况下。例如，访问 `SetAge()` 中的 `age` 的代码，如清单 9.2 所示，可以有如下变体：

```
void SetAge(int humansAge)
{
    this->age = humansAge; // same as: age = humansAge
}
```

> **注意**
>
> 请注意，`this` 指针不会发送到声明为 `static` 的类方法，因为静态函数与类的实例不相关联。相反，它们由所有实例共享。
>
> 在静态函数中使用实例变量时，你需要显式声明一个参数，并将 `this` 指针作为参数发送。

## 与类一起使用 `sizeof()`

你已经学习了使用关键字 `class` 定义自定义类型的基础，这使你能够封装数据属性以及操作该数据的方法。运算符 `sizeof()`（在 Lesson 3“使用变量、声明常量”中介绍）用于确定特定类型的内存需求（以字节为单位）。该运算符对类也适用，基本上报告类声明中包含的每个数据属性所占用的字节总和。取决于你使用的编译器，`sizeof()` 可能会或不会对某些属性在字边界上包含填充。请注意，成员函数及其局部变量在定义类的 `sizeof()` 时不起作用。请参见清单 9.13。

## 清单 9.13 对类及其实例使用 sizeof() 的结果

```
0: #include <iostream>
1: using namespace std;
2: class MyBuffer
3: {
4: private:
5: int* myNums;
6: public:
7: MyBuffer(unsigned int length)
8: {
9: myNums = new int[length]; // allocate memory
10: }
11: ~MyBuffer()
12: {
13: delete[] myNums; // free allocated memory
14: }
15: // other set and get functions to work with myNums
16: };
17: class Human
18: {
19: private:
20: int age;
21: string gender;
22: string name;
23: public:
24: Human(const string& inputName, int inputAge, string inputGender)
25: : name(inputName), age(inputAge), gender(inputGender) {}
26: int GetAge ()
27: {
28: return age;
29: }
30: int main()
31: {
32: MyBuffer buf1(5); // buffer initialized to 5 integers
33: MyBuffer buf2(20);// buffer initialized to 20 integers
34:
42: cout << "sizeof(MyBuffer) = " << sizeof(MyBuffer) << endl;
43: cout << "sizeof(buf1) = " << sizeof(buf1) << endl;
44: cout << "sizeof(buf2) = " << sizeof(buf2) << endl;
45:
46: Human firstMan("Adam", 25, "man");
47: Human firstWoman("Eve", 25, "woman");
48:
49: cout << "sizeof(Human) = " << sizeof(Human) << endl;
50: cout << "sizeof(firstMan) = " << sizeof(firstMan) << endl;
51: cout << "sizeof(firstWoman) = " << sizeof(firstWoman) << endl;
52:
53: return 0;
54: }
```

### 输出

### 32 位编译器输出：

```
sizeof(MyBuffer) = 4
sizeof(buf1) = 4
sizeof(buf2) = 4
sizeof(Human) = 60
sizeof(firstMan) = 60
sizeof(firstWoman) = 60
```

### 64 位编译器输出：

```
sizeof(MyBuffer) = 8
sizeof(buf1) = 8
sizeof(buf2) = 8
sizeof(Human) = 88
sizeof(firstMan) = 88
sizeof(firstWoman) = 88
```

### 分析

在这个输出中，你可以看到，对类使用 `sizeof()` 的结果与使用该类的对象相同。因此，`sizeof(MyBuffer)` 与 `sizeof(buf1)` 相同，因为类占用的字节数在编译时基本是固定的。不要惊讶于 `buf1` 和 `buf2` 的字节大小相同，尽管一个包含 5 个整数，另一个包含 20 个整数；`MyBuffer::m_nums` 是一个 `int*`，指针的大小是固定的，与所指向的数据量无关。输出还表明，与 32 位编译器相比，64 位编译器为相同类型保留了更多的内存空间。这有助于涉及更大地址和数字范围的计算。

## 关键字 struct 及其与 class 的区别

struct 是 C 语言时代的关键字，就实际用途而言，C++ 编译器将其处理得与 class 类似。例外情况适用于访问说明符（public 和 private），当程序员未指定任何说明符时。除非另有说明，结构体中的成员默认为 public（类为 private），除非另有说明，结构体从基结构体进行 public 继承（类为 private）。继承将在 Lesson 10 中详细讨论。

清单 9.13 中类 Human 的 struct 形式如下：

```
struct Human
{
private:
    int age;
    string gender;
    string name;

public:
    Human(const string& inputName, int inputAge, string inputGender)
    : name(inputName), age(inputAge), gender(inputGender) {}

    int GetAge()
    {
        return age;
    }
};
```

如你所见，struct Human 与 class Human 相似，结构体类型的对象实例化也与类类型相似：

```
Human firstMan("Adam", 25, "man"); // an instance of struct Human
```

## 声明类的友元

类不允许外部访问其声明为 private 的数据成员和方法。对于使用关键字 friend 披露为友元类或友元函数的类和函数，此规则被豁免，如清单 9.14 所示。

### 输入

## 清单 9.14 使用 friend 关键字允许外部函数 DisplayAge() 访问私有数据成员

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: class Human
```

