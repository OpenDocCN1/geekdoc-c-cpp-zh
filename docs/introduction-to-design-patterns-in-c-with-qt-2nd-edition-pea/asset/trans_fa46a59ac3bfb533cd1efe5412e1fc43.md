

再次初始化为 24。静态变量 `statNum` 在调用之间持续存在，并保留其在上次调用中获得的值。例如，下次调用该函数时，将显示 1025 并返回 1002。

### static 初始化

未在块或函数中定义的静态对象，在其对应的对象模块首次加载时进行初始化。大多数情况下，这发生在程序启动时，在 `main()` 开始之前。模块加载和变量初始化的顺序取决于实现，因此你绝不应让初始化依赖于不同文件中静态变量的初始值，即使在编译时将该文件列在第一位。

静态对象只构造一次，并持续存在直到程序终止。静态数据成员是具有类作用域的静态对象。

在示例 2.11 中，我们使用内部块，以便引入一些在程序结束前会被销毁的局部对象。

### 示例 2.11 src/static/static-test.cpp

```cpp
#include "static.h"

int main() {
    Thing::showCount();
    Thing t1(3,4), t2(5,6);
    t1.showCount();
    {
        Thing t3(7,8), t4(9,10);
        Thing::showCount();
    }
    Thing::showCount();
    return 0;
}
```

- 1. 此时，不存在任何对象，但所有类静态成员均已初始化。
- 2. 通过对象访问。
- 3. 进入内部代码块。
- 第 7 章，“库与设计模式”
- 4. 通过类作用域解析运算符访问。
- 5. 结束内部块。

以下是编译和运行：

```bash
src/statics> g++ -Wall static.cpp static-test.cpp
src/statics> ./a.out
Count = 0
Count = 2
Count = 4
Count = 2
src/statics>
```

> **静态全局量**
> 
> 当 `static` 应用于全局函数和变量时，其作用可能与你预期的不同。它不改变存储类，而是告诉链接器不要将符号导出到程序的其余部分。这使得符号具有文件作用域，将在第 20.2 节中讨论。

## 2.10 类声明与定义

与图 2.4 所示的双向关系并无太大区别的关系在类中非常常见。要实现它们，编译器在定义另一个类之前需要先了解每个类。起初，你可能会认为每个头文件都应该包含另一个头文件，如示例 2.12 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_116_0.png)

图 2.4 双向关系

### 示例 2.12 src/circular/badegg/egg.h

```cpp
[ . . . ]
#include "chicken.h"
class Egg {
public:
    Chicken* getParent();
};
[ . . . ]
```

当你查看示例 2.13 时问题就变得清晰了，它类似地包含了 egg.h。

### 示例 2.13 src/circular/badegg/chicken.h

```cpp
[ . . . ]
#include "egg.h"
class Chicken {
public:
    Egg* layEgg();
};
[ . . . ]
```

预处理器不允许出现此类循环依赖。在此示例中，任何一个头文件都不需要包含另一个。这样做在每种情况下都会在头文件之间创建不必要的强依赖。

在合适的条件下，C++ 允许你使用前向类声明，而无需包含特定的头文件。

### 示例 2.14 src/circular/goodegg/egg.h

```cpp
[ . . . ]
class Chicken;
class Egg {
public:
    Chicken* getParent();
};
[ . . . ]
```

- 1. 前向类声明。
- 2. 在声明中，如果是指针，则可以。

前向类声明使你能够在没有完整定义的情况下引用符号。这是对编译器的一种隐式承诺，即类的定义将在需要时被 #include。已声明但未定义的类只能用作指针和引用的类型，前提是它们在文件中未被解引用。

我们在源代码模块 egg.cpp 中定义 getParent()，如示例 2.15 所示。请注意，.cpp 文件可以 #include 两个头文件而不会在它们之间造成循环依赖。.cpp 文件对两个头文件都有强依赖，而头文件之间没有依赖关系。

### 示例 2.15 src/circular/goodegg/egg.cpp

```cpp
#include "chicken.h"
#include "egg.h"

Chicken* Egg::getParent() {
    return new Chicken();
}
```

- 1. 需要 Chicken 的定义。

因此，前向类声明使得可以在不创建循环 #include 的情况下定义双向关系，如示例 2.15 所示。我们将依赖关系放在实际需要它们的源代码模块中，而不是放在头文件中。

在 Java 中，你可以在两个（或更多）类之间创建循环的强双向依赖。换句话说，每个类都可以导入并使用（解引用对）另一个类。这种循环依赖使得两个类都更难以维护，因为其中任何一个的更改都可能破坏另一个。这是 C++ 比 Java 更好地保护程序员的一种情况：你不会意外地创建这种关系。

Java 也提供前向类声明，但很少使用，因为 Java 程序不使用单独的头文件和实现文件。

有关详细信息，请参见第 C.2 节。

## 2.11 拷贝构造函数和赋值运算符

C++ 赋予类设计师近乎神一般的权力。对象“生命周期”管理意味着在对象的诞生、复制和死亡期间完全控制其行为。你已经了解构造函数如何管理对象的诞生，以及析构函数如何用于管理对象的死亡。本节探讨复制过程：使用拷贝构造函数和赋值运算符。

拷贝构造函数是具有如下原型的构造函数：

```cpp
ClassName(const ClassName & x);
```

拷贝构造函数的目的是创建一个与同一类中现有对象完全相同的对象副本。

类的赋值运算符重载符号 = 并赋予其特定于类的含义。赋值运算具有一个特定版本，其原型如下：

```cpp
ClassName& operator=(const ClassName& x);
```

由于类中可以有多个重载版本的 operator=()，我们将这个特定版本称为拷贝赋值运算符。

示例 2.16 中的 Fraction 版本有三个静态计数器，在示例 2.17 中定义，以便你可以统计每个成员函数被调用的总次数。这应该能帮助你更好地理解对象何时被复制。

### 示例 2.16 src/lifecycle/copyassign/fraction.h

```cpp
[ ... ]
class Fraction {
public:
	Fraction(int n, int d);
	Fraction(const Fraction& other) ;
	Fraction& operator=(const Fraction& other) ;
	Fraction multiply(Fraction f2) ;
	static QString report() ;

private:
	int m_Numer, m_Denom;
	static int a_assigns;
	static int a_copies;
	static int a_ctors;
};
[ ... ]
```

- 1. 普通构造函数
- 2. 拷贝构造函数
- 3. 拷贝赋值运算符

### 示例 2.17 src/lifecycle/copyassign/fraction.cpp

```cpp
[ . . . ]
int Fraction::s_assigns = 0;
int Fraction::s_copies = 0;
int Fraction::s_ctors = 0;

Fraction::Fraction(const Fraction& other)
    : m_Numer(other.m_Numer), m_Denom(other.m_Denom) {
    ++s_copies;
}

Fraction& Fraction::operator=(const Fraction& other) {
    if (this != &other) {
        m_Numer = other.m_Numer;
        m_Denom = other.m_Denom;
        ++s_assigns;
    }
    return *this;
}

[ . . . ]
```

- 1. 静态成员定义。
- 2. operator=() 在自赋值的情况下应始终不执行任何操作。
- 3. operator=() 应始终返回 *this 以允许链式赋值，即 a=b=c。

示例 2.18 使用此类来创建、复制和赋值一些对象。

### 示例 2.18 src/lifecycle/copyassign/copyassign.cpp

```cpp
#include <QTextStream>
#include "Fraction.h"

int main() {
    QTextStream cout(stdout);
    Fraction twothirds(2, 3);
    Fraction threequarters(3, 4);
    Fraction acopy(twothirds);
    Fraction f4 = threequarters;
}
```

