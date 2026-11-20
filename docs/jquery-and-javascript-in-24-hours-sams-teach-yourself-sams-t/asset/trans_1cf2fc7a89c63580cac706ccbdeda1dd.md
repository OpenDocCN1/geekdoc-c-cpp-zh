

由于这个原因，重载赋值运算符时，你首先必须做的就是使用类似下面的语句删除分配给其指针的内存：

```cpp
delete speed;
```

这行得通，但如果你将 dallas 赋值给它自己会发生什么：

```cpp
dallas = dallas;
```

没有程序员会故意这样做，但类必须能够处理这种情况，因为它可能会意外发生。引用和解引用指针可能会掩盖对象正在被赋值给它自己的事实。

如果不防范这个问题，自赋值会导致 dallas 删除其自身的内存分配。完成此操作后，当它准备从赋值号右侧复制内存时，该内存已经不存在。

如果赋值运算符使用 this 指针检查赋值运算符右侧是否为对象本身，就可以防止这种情况。

清单 15.5 中的 Assignment 类使用重载来定义自定义赋值运算符，并避免同一对象问题。

### LISTING 15.5 The Full Text of Assignment.cpp

```cpp
#include <iostream>

class Tricycle
{
public:
    Tricycle();
    // copy constructor and destructor use default
    int getSpeed() const { return *speed; }
    void setSpeed(int newSpeed) { *speed = newSpeed; }
    Tricycle operator=(const Tricycle&);

private:
    int *speed;
};

Tricycle::Tricycle()
{
    speed = new int;
    *speed = 5;
}

Tricycle Tricycle::operator=(const Tricycle& rhs)
{
    if (this == &rhs)
        return *this;
    delete speed;
    speed = new int;
    *speed = rhs.getSpeed();
    return *this;
}

int main()
{
    Tricycle wichita;
    std::cout << "Wichita's speed: " << wichita.getSpeed()
        << std::endl;
    std::cout << "Setting Wichita's speed to 6 ..." << std::endl;
    wichita.setSpeed(6);
    Tricycle dallas;
    std::cout << "Dallas' speed: " << dallas.getSpeed()
        << std::endl;
    std::cout << "Copying Wichita to Dallas ..." << std::endl;
    wichita = dallas;
    std::cout << "Dallas' speed: " << dallas.getSpeed()
        << std::endl;
    return 0;
}
```

Assignment 运行时会产生以下输出：

Wichita's speed: 5
Setting Wichita's speed to 6 ...
Dallas' speed: 5
Copying Wichita to Dallas ...
Dallas' speed: 5

清单 15.5 重新引入了 Tricycle 类，省略了拷贝构造函数和析构函数以节省空间。在第 10 行声明了赋值运算符，在第 22-30 行对其进行定义。

在第 24 行，当前对象（正在被赋值的 Tricycle）会被测试，以查看它是否与正在被赋值的 Tricycle 相同。这是通过检查 rhs 的地址是否与 this 指针中存储的地址相同来完成的。

相等运算符 (==) 也可以重载，使你能够自行确定对象相等的含义。

## 转换运算符

当你尝试将内置类型（例如 int 或 unsigned short）的变量赋值给用户定义的类的对象时会发生什么？清单 15.6 重新引入了 Counter 类，并尝试将 int 类型的变量赋值给 Counter 对象。

### 注意

清单 15.6 无法编译，原因你在准备它后会了解。

### LISTING 15.6 The Full Text of Counter5.cpp

```cpp
#include <iostream>

class Counter
{
public:
    Counter();
    ~Counter() {}
    int getValue() const { return value; }
    void setValue(int newValue) { value = newValue; }
private:
    int value;
};

Counter::Counter()
value(0)
{
}

int main()
{
    int beta = 5;
    Counter alpha = beta;
    std::cout << "alpha: " << alpha.getValue() << std::endl;

    return 0;
}
```

当你尝试编译此程序时，它会失败，并报错关于在第 21 行尝试将 int 转换为 Counter 对象。

第 3-12 行声明的 Counter 类只有默认构造函数。它没有声明将 int 转换为 Counter 对象的特定成员函数，因此第 21 行会触发编译错误。如果没有这样的函数，编译器无法推断出应将 int 赋值给对象的成员变量 value。

Counter6 程序（清单 15.7）通过创建转换运算符（即接受 int 并生成 Counter 对象的构造函数）来纠正此问题。

### LISTING 15.7 The Full Text of Counter6.cpp

```cpp
#include <iostream>

class Counter
{
public:
    Counter();
    ~Counter() {}
    Counter(int newValue);
    int getValue() const { return value; }
    void setValue(int newValue) { value = newValue; }
private:
    int value;
};

Counter::Counter():
    value(0)
{}

Counter::Counter(int newValue):
    value(newValue)
{}

int main()
{
    int beta = 5;
    Counter alpha = beta;
    std::cout << "alpha: " << alpha.getValue() << std::endl;
    return 0;
}
```

此代码编译成功，并产生以下输出行：

alpha: 5

重要的变化在第 8 行，构造函数被重载以接受 int，在第 19-21 行实现了构造函数。此构造函数的效果是根据 int 创建一个 Counter。

有了这个构造函数，编译器知道在将整数赋值给第 26 行的 Counter 对象时应调用它。

## int() 运算符

前面的项目演示了如何将内置类型赋值给对象。也可以将对象赋值给内置值，如下面的代码所示：

```cpp
Counter gamma(18);
int delta = gamma;
cout << "delta = " << delta << "\n";
```

如果将此代码添加到 Counter6 程序中，它将无法成功编译。该类知道如何从整数创建 Counter，但不知道如何完成反向操作，即从 Counter 创建整数。

C++ 提供了可以添加到类中的转换运算符，用于指定如何执行到内置类型的隐式转换。清单 15.8 中的 Counter7 程序说明了这一点。

### LISTING 15.8 The Full Text of Counter7.cpp

```cpp
#include <iostream>

class Counter
{
  public:
    Counter();
    ~Counter() {}
    Counter(int newValue);
    int getValue() const { return value; }
   void setValue(int newValue) { value = newValue; }
   operator unsigned int();
  private:
    int value;
};

Counter::Counter() :
  value(0)
{
}

Counter::Counter(int newValue):
  value(newValue)
{}

Counter::operator unsigned int()
{
return (value);
}

int main()
{
Counter epsilon(19);
int zeta = epsilon;
std::cout << "zeta: " << zeta << std::endl;
return 0;
}
```

此程序产生以下输出：

zeta: 19

在第 11 行声明了转换运算符。请注意，它没有返回值。此函数的实现在第 24-27 行。第 26 行返回对象的 value 成员变量的值。函数返回的整数与函数声明中的类型匹配。

现在编译器知道如何将整数转换为 Counter 对象，反之亦然，因此它们可以相互自由赋值。

请注意，转换运算符不指定返回值，尽管它们确实返回一个转换后的值。

## 摘要

运算符重载是 C++ 语言最强大的特性之一。通过定义你设计的类中运算符的行为，你可以更轻松地使用这些类的对象。

C++ 中几乎所有运算符都可以重载。

正如你在使用内置类型时所见，使用运算符操作对象比调用成员函数要容易得多。它还会产生更易于理解的程序。

当然，这假设重载运算符的行为与它们在内置类型上的工作方式一致。

