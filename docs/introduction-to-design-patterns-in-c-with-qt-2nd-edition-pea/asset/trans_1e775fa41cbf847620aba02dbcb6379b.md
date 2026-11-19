

与使用对象需要不同的语法。此外，指针的意外误用可能导致数据损坏，进而引发难以查找和修复的运行时错误。在 C++（以及 C99）中，你可以按引用传递，这种机制提供与按指针传递相同的性能。使用对象时，这允许使用 (.) 运算符间接访问成员。

**引用参数** 只是一个作为其他东西别名的参数。要将参数声明为引用，请在类型名和参数名之间放置 & 字符。

函数的引用参数由调用函数时传递的实际参数初始化。该参数必须是，与任何引用一样，一个非 const 左值。对函数中非 const 引用参数的更改会导致用于初始化该参数的参数对象发生更改。此功能可用于定义函数，此类函数通常最多只能返回一个值，但会导致多个参数对象发生更改，从而有效地使函数能够返回多个值。示例 5.13 展示了如何将引用参数与整数一起使用。

### 示例 5.13 src/reference/swap.cpp

```
#include <iostream>
using namespace std;

void swap(int& a, int& b) {
    int temp = a;
    cout << "Inside the swap() function:\n"
         << " address of a: " << &a
         << " address of b: " << &b
         << " address of temp: " << &temp << endl;
    a = b;
    b = temp;
}

int main() {
    int n1 = 25;
    int n2 = 38;
    int n3 = 71;
    int n4 = 82;
    cout << "Initial values:\n"
         << " address of n1: " << &n1
         << " address of n2: " << &n2
         << " value of n1: " << n1
         << "\n\t\\tvalue of n2: " << n2
         << "\naddress of n3: " << &n3
         << "\t\\taddress of n4: " << &n4
         << "\n\\tvalue of n3: " << n3
         << "\t\\t\\tvalue of n4: " << n4
         << endl;
    cout << "\nMaking the first call to swap() " << endl;
    swap(n1,n2);
    cout << "After the first call to swap():\n"
         << "\taddress of n1: " << &n1
         << "\t\\taddress of n2: " << &n2
         << "\n\\tvalue of n1: " << n1
         << "\t\\t\\tvalue of n2: " << n2
         << endl;
    cout << "\nMaking the second call to swap() " << endl;
    swap(n3,n4);
    cout << "After the second call to swap():\n"
         << "\taddress of n3: " << &n3
         << "\t\\taddress of n4: " << &n4
         << "\n\\tvalue of n3: " << n3
         << "\t\\t\\tvalue of n4: " << n4 << endl;
    return 0;
}
```

此程序中有额外的输出语句，以帮助跟踪重要变量的地址。

初始值：
n1 的地址: 0xbffff3b4           n2 的地址: 0xbffff3b0
n1 的值: 25                      n2 的值: 38
n3 的地址: 0xbffff3ac            n4 的地址: 0xbffff3a8
n3 的值: 71                      n4 的值: 82

最初，程序栈可能类似于图 5.1 所示。

![](img/12fdd2321a174fc4308428425c32fe0d_180_0.png)

图 5.1 第一个 swap() 调用之前

随着程序的执行，你会看到如下输出：

```
Making the first call to swap()
Inside the swap() function:
address of a: 0xbffff3b4 address of b: 0xbffff3b0
address of temp: 0xbffff394
```

当引用被传递给函数时，压入栈中的值是地址，而不是右值。从底层实现来看，按引用传递非常类似于按指针传递。此时栈可能类似于图 5.2。

![](img/12fdd2321a174fc4308428425c32fe0d_181_0.png)

图 5.2 第一个 swap() 内部

```
After the first call to swap():
address of n1: 0xbffff3b4 address of n2: 0xbffff3b0
value of n1: 38 value of n2: 25
Making the second call to swap()
Inside the swap() function:
```

图 5.3 显示了打印上述行后的栈状态。

![](img/12fdd2321a174fc4308428425c32fe0d_181_1.png)

图 5.3 第二个 swap() 内部

```
address of a: 0xbffff3ac         address of b: 0xbffff3a8
address of temp: 0xbffff394
After the second call to swap():
address of n3: 0xbffff3ac      address of n4: 0xbffff3a8
value of n3: 82 value of n4: 71
```

swap() 函数在第一次调用时实际操作的是 n1 和 n2，在第二次调用时操作的是 n3 和 n4。

按引用传递语法提供了按指针传递的替代方案。从底层实现来看，它使用指针实现且不会复制值。按指针传递与按引用传递的主要区别在于：使用指针时必须对其解引用，而使用引用时可以像访问被引用实体一样访问它。

> **按指针传递还是按引用传递？**
> 
> 当有选择时，通常更倾向于使用引用而不是指针，因为这可以减少程序员意外损坏内存的位置。只有在需要管理对象（创建、销毁、添加到托管容器）时，才需要对指针进行操作，而这些例程通常可以封装为成员函数。

## 5.6 指向 const 的引用

将引用参数声明为 const 会告诉编译器确保函数不会尝试更改该对象。对于大于指针的对象，指向 const 的引用是值参数的高效替代方案，因为不会复制数据。示例 5.14 包含三个函数，每个函数以不同的方式接受参数。

### 示例 5.14 src/const/reference/constref.cpp

```
#include <QString>

class Person {
public:
    void setNameV( QString newName ) {
        newName = " Smith";
        m_Name = newName;
    }

    void setNameCR( const QString& newName ) {
        // newName += " Python";
        m_Name = newName;
    }

    void setNameR( QString& newName ) {
        newName += " Dobbs";
        m_Name = newName;
    }

private:
    QString m_Name;
}

#include <QDebug>

int main() {
    Person p;
    QString name( "Bob" );
    p.setNameCR( name );
    // p.setNameR( "Monty" );
    p.setNameCR( "Monty" );
    p.setNameV( "Connie" );
    p.setNameR( name );
    qDebug() << name;
}
```

- 1. 更改即将被销毁的临时对象。
- 2. 错误：无法更改 const&。
- 3. 更改原始 QString。
- 4. 未创建临时对象。
- 5. 错误：无法转换为 QString&。
- 6. char* 转换为临时对象并按 const 引用传递。
- 7. 创建临时 QString #1 以将 char* 转换为 QString。按值传递时会创建临时 #2。
- 8. 未创建临时对象。

## 5.7 函数返回值

有些函数在完成其设计任务时会返回一个值。临时返回对象的空间通常是一个寄存器（如果能放下），但有时是分配在栈上的对象。临时返回对象在执行 return 语句时初始化，并存在足够长的时间以供包含函数调用的任何表达式使用。它通常是函数局部对象的副本，或是由 return 语句中的表达式构造的对象。

## 5.8 从函数返回引用

有时设计函数以返回引用会很有用。例如，这使得可以像这样链式操作：

```
cout << thing1 << thing2 << thing3 ... ;
```

引用返回（尤其是 *this）用于为成员函数提供左值行为。

与引用参数一样，可以通过指定其别名对象为 const 来保护引用返回。

示例 5.15 捕获了引用返回的精髓。

### 示例 5.15 src/reference/maxi.cpp

```
#include <iostream>
using namespace std;
int& maxi(int& x, int& y) {
    return (x > y) ? x : y;
}
int main() {
    int a = 10, b = 20;
    maxi(a, b) = 5;      1
    maxi(a, b) += 6;     2
    ++maxi(a, b);        3
    cout << "a = " << a << '\t' << b << endl;
    return 0;
}
```

### 输出：

17   5

- 1 将值 5 赋给 b。
- 2 将 a 增加 6，a 现在是 16。
- 3 将 a 增加 1。

如 main() 函数所示，函数 maxi() 的引用返回值使表达式 maxi(a,b) 成为可修改的左值。

> 注意
> 小心不要让函数返回指向临时（局部）对象的引用。稍加思考就能明白这一限制的原因：当函数返回时，其局部变量会被销毁。

```
int& max(int i, int j) {
    int retval = i > j ? i : j;
    return retval;
}
```

如果你运气好，像前面这样的代码可能会生成编译器警告，但（不幸的是）编译器不将其视为错误。以下是较新版本 C++ 给出的警告。

```
badmax.cpp:4: warning: reference to local variable 'retval' returned
```

示例 5.16 展示了一个更实际的引用返回优势示例，该示例为向量定义了一些常用运算符。

## 5.9 基于 const 的重载

const 会更改成员函数的签名。这意味着函数可以基于 const 性进行重载。示例 5.16 是一个自制向量类的示例，其成员函数以这种方式重载。

