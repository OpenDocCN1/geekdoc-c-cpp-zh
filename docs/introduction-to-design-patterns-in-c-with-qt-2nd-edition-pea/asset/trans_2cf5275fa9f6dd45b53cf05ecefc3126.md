

![](img/12fdd2321a174fc4308428425c32fe0d_383_0.png)

图 10.11 文本文件浏览器

- 3. QTextEdit 提供撤销和重做方法。研究这些功能，并讨论可以撤销或重做的操作。

## 10.8 复习问题

- 1. QMainWindow 的主要特性有哪些？
- 2. 如何在 QMainWindow 中安装 QMenuBar？
- 3. 如何保存并稍后恢复 GUI 应用中小部件的大小、位置和布局？
- 4. 什么是中心小部件？
- 5. 小部件如何成为中心小部件？
- 6. 停靠小部件用于什么？
- 7. 一个应用程序中可以有多少个停靠小部件？
- 8. 如何使用停靠小部件？
- 9. 什么是动作？
- 10. 如何使用动作？
- 11. 什么是动作组？为什么要在应用程序中使用一个？
- 12. 如何让不懂英语的人也能使用你的应用程序？

## 泛型和容器

本章更深入地探讨了泛型主题。泛型是可以同样轻松地作用于对象和基本类型的类和函数。Qt 容器类是基于模板的泛型类，我们展示了列表、集合和映射的用法。本章还讨论了重载运算符、托管容器和隐式共享。

### 11.1 泛型和模板

C++ 支持四类不同的类型：

- 基本类型：`int`、`char`、`float`、`double` 等。
- 指针
- `class/struct` 的实例
- 数组

由于这四类不同的类别没有共同的基础类型，如果不使用 **模板**，要编写能够作用于多个类别的泛型函数和类将会很困难。模板为 C++ 编译器提供了一种手段，用于生成带参数化类型的类和函数的不同版本，并具有共同行为。它们通过使用关键字 `template` 以及用尖括号 `<>` 括起来的模板参数来区分。

**模板参数**与函数参数不同，它不仅可以传递值和类型，还可以传递类型表达式。

```cpp
template <class T> class String { ... };
template <class T, int max> class Buffer {
    T v[max];
};
String<char> sl;
Buffer<int, 10> intBuf10;
```

#### 11.1.1 函数模板

函数模板创建遵循相同模式的类型检查函数。示例 11.1 定义了一个模板函数，通过反复应用 `operator*=` 将类型 `T` 的值提升到 `exp` 次幂。

#### 示例 11.1 src/templates/template-demo.cpp

```cpp
[ ... ]
template <class T> T power (T a, int exp) {
    T ans = a;
    while (--exp > 0) {
        ans *= a;
    }
    return (ans);
}
```

同样，编译器必须做额外工作来提供 C++ 的这一便捷功能。编译器会扫描你的代码，并根据函数调用中提供的参数类型生成尽可能多的不同函数体，以便所有调用都能在编译时解析，如示例 11.2 所示。尽管模板参数中包含关键字 `class`，但 `T` 可以是类 _或_ 基本类型。在此示例中，对类型 `T` 的唯一限制是它必须是定义了 `operator*=` 的类型。

#### 示例 11.2 src/templates/template-demo.cpp

```cpp
[ . . . ]

int main() {
    Complex z(3,4), z1;
    Fraction f(5,6), f1;
    int n(19);
    z1 = power(z,3);                            1
    f1 = power(f,4);                            2
    z1 = power<Complex>(n, 4);                  3
    z1 = power(n,5);                            4
}
```

- 1. 第一次实例化：T 是 Complex。
- 2. 第二次实例化：T 是 Fraction。
- 3. 如果实际参数不够“具体”，请提供显式模板参数。
   这将导致调用一个已经实例化的函数。
- 4. 将调用哪个版本？

每当编译器第一次看到带特定参数类型组合的模板函数被使用时，我们就说该模板已被 **实例化**。随后对 `power(Complex, int)` 或 `power(Fraction, int)` 的使用将转化为普通函数调用。

> 注意 重载函数与同一模板函数的多个特例化之间的一个重要区别在于，重载函数必须返回相同的类型。示例 11.2 展示了模板 `power()` 函数的不同版本，具有不同的返回类型。重载函数必须具有相同的返回类型。

##### 11.1.1.1 练习：函数模板

- 1. 完成示例 11.2。特别是，编写泛型 `Complex` 和 `Fraction` 类，并修复 `main()` 使其能够工作并使用这些类。

- 2. 根据示例 5.13 编写 `swap()` 的模板版本。编写客户端代码对其进行彻底测试。

- 3. 是否存在 `swap()` 不适用的类型？

- 4. 指定模板 swap 函数中类参数的限制。

#### 11.1.2 类模板

与函数一样，类也可以使用参数化类型。类模板指定如何生成特定类型的泛型数据结构。所有 Qt 容器类以及标准模板库（STL）中的所有容器都是参数化的。参数回答了“容器装什么？”这个问题。图 11.1 展示了两个模板类的 UML 图。

![](img/12fdd2321a174fc4308428425c32fe0d_388_0.png)

图 11.1 基于模板的栈

UML 在类框的右上角的小偏移框中定位模板参数。示例 11.3 包含这些类的定义。

#### 示例 11.3 src/containers/stack/stack.h

```cpp
[ . . . ]

#include <QDebug>
template<class T> class Node {
public:
    Node( T value ): m_Value(value), m_Next(0) {}
    ~Node() ;
    T GetValue() const { return m_Value;}
    void setValue( T value) {m_Value = value;}
    Node<T>* getNext() const {return m_Next;}
    void setNext(Node<T>* next) {m_Next = next;}

private:
    T m_Value;
    Node<T>* m_Next;
};

template<class T> Node<T>::~Node() {
    qDebug() << m_Value << " deleted " << endl;
    if(m_Next) {
        delete m_Next;
    }
}

template<class T> class Stack {
public:
    Stack(): m_Head(0), m_Count(0) {}
    ~Stack<T>() { delete m_Head; }
    void push(const T& t);
    T pop();
    T top() const;
    int count() const;
private:
    Node<T>* m_Head;
    int m_Count;
};
```

所有模板定义（类 *和* 函数）都必须出现在头文件中。这是编译器从模板声明生成代码所必需的。

请注意，在示例 11.3 和示例 11.4 中，所需的模板声明代码 `template<class T>` 位于每个名称中带有模板参数的类或函数定义之前。

#### 示例 11.4 src/containers/stack/stack.h

```cpp
[ . . . ]

template <class T> void Stack<T>::push(const T& value) {
    Node<T>* newNode = new Node<T>(value);
    newNode->setNext(m_Head);
    m_Head = newNode;
    ++m_Count;
}

template <class T> T Stack<T>::pop() {
    Node<T>* popped = m_Head;
    if (m_Head == 0) {
        m_Head = m_Head->getNext();
        T retval = popped->getValue();
        popped->setNext(0);
        delete popped;
        --m_Count;
    }
    return retval;
}

return 0;
}
```

对象的创建在模板函数 push() 中以泛型方式处理。Node<T> 类的析构函数递归删除 Node 指针，直到遇到 m_next 指针为零的指针。以这种方式控制 Node<T> 对象的创建和销毁，使 Stack<T> 能够完全管理其动态内存。示例 11.5 包含一些客户端代码来演示这些类。

#### 示例 11.5 src/containers/stack/main.cpp

```cpp
#include <QDebug>
#include <string>
#include "stack.h"

int main() {
    Stack<int> intStack1, intStack2;
}
```

这是对指针调用 delete 会自动调用与该指针关联的析构函数这一事实的结果。

