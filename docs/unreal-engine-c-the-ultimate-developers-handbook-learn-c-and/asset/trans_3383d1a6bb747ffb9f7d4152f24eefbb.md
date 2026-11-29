

```
{
public:
void P_F();
};
class C : public P
{
public:
void C_F();
};
```

```
int main()
{
P p;
C c;
p.P_F();
c.P_F();
c.C_F();
system("pause");
}
```

```
void P::P_F() { std::cout << "P Function()" << std::endl; }
void C::C_F() { std::cout << "C Function()" << std::endl; }
```

我们创建了一个名为 P 的父类，它具有一个公共函数 P_F，该函数将 "P Function()" 打印到屏幕上。然后我们从 P 派生了一个子类，名为 C，它有自己类似的函数。当使用 cout 和 endl 时，我们在它们前面加上了 std 和作用域解析运算符 (::)，因为这次我们没有使用 using namespace std; 这一行。通过用命名空间名称和作用域解析运算符对它们进行限定，可以确保它们被识别为属于该命名空间，从而可以访问。

Output for the above program is:

![](img/a1b5599f48baeb859393ce93e4e978a5_138_0.png)

图 4.14：父类和子类在行动中

如您所见，从父类 P 的对象调用父函数 P_F 按预期工作。我们还看到，从子类 C 调用同一个函数也能正常工作，因为 C 从 P 继承了该函数。然后我们调用 C_F，这是 C 独有的函数。

假设 C 没有自己的函数，而是希望 C 拥有其从 P 继承的函数的自己的版本。这称为 **函数重写**（不要与函数重载混淆），通过将父版本的函数设为 **虚函数** 来实现。当函数被重写时，最好像下面的示例中那样将函数标记为重写。

```
#include <iostream>
#include <string>

class P
{
public:
    P() { std::cout << "P()\n"; }
    P(std::string constructor_message) { std::cout << constructor_message << std::endl; }
    virtual void F(std::string message);
};

class C : public P
{
public:
    C() { std::cout << "C()\n"; }
    C(std::string constructor_message): P(constructor_message) {} 
    virtual void F(std::string message) override;
};
```

```
int main()
{
    std::cout << "Calling P() and C()\n";
    P p;
    C c;
    std::cout << std::endl;

    std::cout << "Calling overloads with strings:\n\n";
    P p_message("p_message");
    C c_message("c_message");
    std::cout << std::endl;

    std::cout << "Calling P.F() and C.F()\n\n";
    p.F("Calling F()");
    c.F("Calling F()");
    std::cout << std::endl;

    system("pause");
}
```

```
void P::F(std::string message) { std::cout << "P version:" << message << std::endl; }
void C::F(std::string message) { std::cout << "C version:" << message << std::endl; }
```

上述函数的输出为：

![](img/a1b5599f48baeb859393ce93e4e978a5_140_0.png)

图 4.15：重写函数

请注意几点重要事项。我们为 P 构造函数创建了两个重载：一个不带参数，另一个带有会打印到屏幕上的字符串 constructor_message。同样，C 也有两个构造函数，但 C 通过在构造函数的右括号之后、函数体左花括号之前放置冒号 (:) 来调用父版本的构造函数。在此处放置冒号后，冒号后面可以调用父版本的构造函数。P 具有一个函数 F，它接受一个字符串作为输入，在打印 “P version:” 之后将该字符串打印到屏幕上，以便我们可以看到哪个版本在调用该函数。C 重写了这个函数，它的版本出于同样的原因会说 “C version:”。

现在让我们观察输出的一些含义。首先，请注意，在构造 P 对象 p 时，P 构造函数被调用了一次。但随后我们看到，在调用 C 构造函数之前，它又被调用了一次，因为 “P()” 在屏幕上被打印了两次。这是因为当我们创建 C 对象 c 时，父版本的构造函数是 **除了** 子版本之外被调用的。这会自动发生，是你必须意识到的事情。如果你希望选择调用哪个版本的父构造函数，必须通过在构造函数括号后放置冒号来指定哪一个，就像我们对 C 的第二个构造函数重载所做的那样。我们可以看到，当我们创建 P 对象 p_message 时，我们调用了 P 的第二个构造函数，因为我们传入了字符串值 "p_message"。然后我们创建了一个名为 c_message 的 C 对象，通过传入字符串值 “c_message” 来调用其第二个构造函数。从输出中可以看到，我们选择在构造 C 时调用 P 的第二个构造函数。由于 C 的这个构造函数重载在函数体中不执行任何操作，因此这是我们从 c_message 的构造中看到的唯一结果。最后，我们分别对 p 和 c 调用 F，并看到我们得到了每个类的函数版本。

我们现在已经看到，当基类版本被标记为 virtual 时，派生类可以重写其从基类继承的函数。我们了解到，派生类上的重写版本应该标记为 override，以表明该函数确实正在重写基类版本（如果未标记 override，编译器会自动将其视为重写）。我们还看到，当构造派生类时，基类构造函数会自动被调用。我们了解到，可以通过在派生构造函数的右括号后跟随冒号，然后放置对特定基类构造函数重载的调用，来指定调用哪个版本的基类。

现在我们已经理解了继承，准备好进入 C++ 编程语言的下一个主要主题：指针。

## 指针

指针是 C++ 中最重要的主题之一。有了指针，你可以使程序运行得更高效，从而更快。游戏中的低效编程会影响用户体验。因此，在编程游戏时，尤其是在使用 Unreal Engine 编程时，使用指针是常规操作。那么，指针到底是什么呢？

指针是一个存储地址的变量。就这么简单。你程序中的每个变量都代表存储在计算机内存某处的数据，这些内存位置中的每一个都有一个地址。指针只是一个存储内存地址的变量。让我们来看看如何在程序中使用指针。

```
#include <iostream>
#include <string>

class A
{
public:
    A();
    A(int i_data, float f_data);
    void F(std::string message);
    void SetIntData(int i_data) { int_data = i_data; }
    void SetFloatData(float f_data) { float_data = f_data; }
    void PrintData();

private:
    int int_data;
    float float_data;
};

int main()
{
    std::cout << "Creating an A object:\n\n";
    A a;
    a.SetIntData(9);
    a.SetFloatData(2.18);
    a.PrintData();

    std::cout << "\n\nCreating a pointer to an A object:\n\n";
    A* A_ptr = &a;
    std::cout << "Calling F from the pointer:\n";
    (*A_ptr).F("Call F.");

    std::cout << "\nCalling methods using arrow notation:\n\n";
    A_ptr->SetIntData(3);
    A_ptr->SetFloatData(4.99f);
    A_ptr->PrintData();
}
```

```
std::cout << "Creating an A object dynamically:\n\n";

A* a_dyn = new A(42, 9.587f);
a_dyn->PrintData();
delete a_dyn;

std::cout << std::endl;

system("pause");
}
```

```
A::A() { std::cout << "A()\n"; }
A::A(int i_data, float f_data): int_data(i_data), float_data(f_data) {
std::cout << "A()\n"; }
void A::F(std::string message) { std::cout << "A message: " << message << std::endl; }
void A::PrintData() { std::cout << "Int Data: " << int_data << " Float Data: " << float_data << std::endl; }
```

上述程序的输出如下所示。

![](img/a1b5599f48baeb859393ce93e4e978a5_144_0.png)

图 4.16：显示指针使用情况的输出

上述代码中发生了几件事。让我们逐一分析。

首先，我们创建了一个名为 A 的类，并为其提供了两个构造函数重载。第一个重载不带参数，并将 "A()\n" 发送到 cout 命令。第二个构造函数使用冒号 (:) 运算符来初始化两个变量。我们之前看到如何通过在构造函数括号后使用此运算符来指定调用哪个父构造函数重载，但现在我们看到也可以用这种方式初始化成员变量。

我们还创建了一些成员函数。F 向屏幕打印一条消息。SetIntData 和 SetFloatData 分别设置私有变量 int_data 和 float_data。PrintData 将这些变量的值打印到屏幕上。

在 main 函数中，我们首先要做的是创建一个名为 a 的 A 对象。我们调用 setter 函数为其私有成员赋值，然后调用 PrintData 将它们打印到屏幕上。

