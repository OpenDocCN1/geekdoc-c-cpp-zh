

    goto found;
}
return -1;

found:
    return i;
}
[ . . . . ]

- 1. 最好使用 break 或 continue。
- 2. goto 充当标签的前向声明。

标签的一个相关但危险性较小的用法是在 switch 语句块中。switch 语句是一种计算得出的 goto 语句，由于其动作包含在单个块中，因此不会产生 goto 可能引起的同类验证问题。示例 20.4 展示了 switch 用法的示例。

### 示例 20.4 src/switch/switchdemo.cpp

```
#include <QTextStream>
#include "usermanager.h"

QTextStream cout(stdout);
QTextStream cin(stdin);
enum Choices { LOAD = 1, ADD, CHANGE, CHECK, SAVE, LIST, QUIT };   1

// Function Prototypes
void addUsers(UserManagers&);
void changePassword(UserManagers&);
Choices menu();

// etc.

int main() {
    // some code omitted
    while (1) {
        switch (menu()) {   2
        case LOAD:
            cout << "Reading from file ...\n"
                << um.loadList() << " loaded to list"
                << endl;
        break;
        case ADD:
            cout << "Adding users to the list ..." << endl;
            addUsers(um);
            break;
        case SAVE:
            cout << "Saving changes ...\n"
            << um.saveList() << " users in file" << endl;
            break;
        case CHANGE:
            cout << "Changing password ..." << endl;
            changePassword(um);
            break;
        case CHECK:
            cout << "Checking a userid/pw combo ..." << endl;
            checkUser(um);
            break;
        case LIST:
            cout << "Listing users and passwords ...\n";
            um.listUsers();
            break;
        case QUIT:
            cout << "Exiting the program ..." << endl;
            return 0;
        default:
            cout << "Invalid choice! " << endl;
        }
    }
}
```

- 1. enums 在第 19 章 "Types and Expressions" 中讨论。
- 2. menu() 从用户处获取一个值。

如前面在第 19.2.2 节中所观察到的，case 标签（default 除外）与普通标签不同，因为它们必须是整型常量。case 标签的作用域是整个 switch 语句，因此你可以称其为 switch 作用域。标签有时用于解决各种兼容性问题。例如，标签用于防止 C++ 编译器在某些类定义中对 signals: 和 slots: 声明感到困惑（第 8.3 节）。

> **注意**
> 尽管 goto 是 C++ 语言的一部分，但你不应该使用它。

## 3. 命名空间作用域。

在命名空间内声明的标识符具有**命名空间作用域**。它可以在命名空间定义中，声明**下方**的任何位置使用。命名空间定义是**开放**的，可以被扩展。对同一命名空间的后续定义只是向其中添加项目，如示例 20.5 所示。任何尝试在命名空间**内**重新定义项目都会产生编译错误。

### 示例 20.5 src/namespace/openspace/opendemo.txt

```
//File: a.h
#ifndef A_H_
#define A_H_

#include <iostream>
namespace A {
    using namespace std;
    void f() { cout << "f from A\n"; }
    void g() { cout << "g from A\n"; }
}
#endif

//File: new_a.h
#ifndef NEW_A_H_
#define NEW_A_H_
#include <iostream>

namespace A {
    //void k() { h(); }       1
    //void g() { cout << "Redefine g()\n"; }   2
    void h() {
        cout << "h from newA\n";
        g();
    }
}
#endif

//File: opendemo.cpp
#include "a.h"
#include "new_a.h"

int main() {
    using namespace A;
    f();
    h();
}
/*Run
openspace> ./a.out
f from A
h from newA
g from A
openspace>
*/
```

- 1. 错误！
- 2. 错误！

## 4. 类作用域。

在类定义内声明的标识符具有类作用域。类作用域是类定义中的任何位置或成员函数体内。

## 5. 文件作用域。

声明不在花括号之间的标识符，如果被声明为 static，可以具有文件作用域。其作用域从声明处延伸到文件末尾。关键字 static 将标识符对其他源文件隐藏，并将其作用域限制在声明它的文件中。文件作用域变量不能被声明为 extern 并从另一个文件访问。

文件作用域变量，因为它们未被导出，因此不会扩展（污染）全局命名空间。它们常用于 C 程序中，因为 C 没有类似于类成员 private 的实现隐藏特性。

- 1. 在引用成员的声明上方包含内联函数定义。
- 2. 请记住，非静态成员的作用域不包括静态成员函数体。

> 文件作用域在 C++ 中可用，以便与 C 保持向后兼容，但应尽可能使用命名空间或静态类成员代替。

## 6. 全局作用域。

声明不在花括号之间且未被声明为 `static` 的标识符被认为具有**全局作用域**。此类标识符的作用域从声明处开始，一直到源代码文件的底部，但可以通过使用 `extern` 关键字将其扩展到其他源文件。`extern` 声明可用于访问其他源文件中全局定义的标识符。

在 C++ 中，为变量使用全局作用域是不必要的。一般来说，只有类和命名空间应在全局作用域中定义。如果你需要一个“全局”变量，可以通过使用 `public static` 类成员或 `namespace` 成员来实现类似的效果。因为编译器一次只处理一个源文件，只有链接器（或模板编译器）会对全局作用域和文件作用域做出强烈区分，如示例 20.6 所示。

### 示例 20.6 全局作用域与文件作用域

```
In file 1:
int gi;        // global
int g2;        // global
static int g3; // keyword static limits g3 to file scope
(etc.)

In file 2:
int gi;        // linker error!
extern int g2; // OK, share variable space
static int g3; // okay, 2 different variable spaces
(etc.)
```

`namespace` 中的标识符可以通过使用**作用域解析运算符** `NamespaceName::` 来全局可用。它还可以通过 `using` 关键字在不使用作用域解析的情况下提供给其他作用域。

命名空间变量和静态类成员具有静态存储，可以全局访问。它们类似于全局变量，但不会扩展（污染）全局命名空间。有关更多详细信息，请参见第 20.4 节。

## 20.2.2 文件作用域与块作用域及 operator::

你已经见过并使用了作用域解析运算符，用于扩展类的作用域或通过 ClassName:: 访问其成员。类似的语法用于通过 NamespaceName:: 访问命名空间中的单个符号。C++ 还具有一个（一元）文件作用域解析运算符 ::，它允许从封闭作用域内部访问全局、命名空间或文件作用域对象。以下练习涉及在各种作用域中使用此运算符。

### 20.2.2.1 练习：文件作用域与块作用域及 operator::

- 1. 确定示例 20.7 中每个变量的作用域。
- 2. 扮演计算机并预测程序的输出。

### 示例 20.7 src/early-examples/scopex.cpp

```
#include <iostream>
using namespace std;

long x = 17;
float y = 7.3;
static int z = 11;

class Thing {
    int m_Num;
public:
    static int s_Count;
    Thing(int n = 0) : m_Num(n) { ++s_Count; }
    ~Thing() { --s_Count; }
    int getNum() { return m_Num; }
};

int Thing::s_Count = 0;
Thing t(11);

int fn(char c, int x) {
  int z = 5;
  double y = 6.933;
  { char y;
    Thing z(4);
    y = c + 3;
    ::y += 0.3;
    cout << y << endl;
  }
  cout << Thing::s_Count
       << endl;
  y /= 3.0;
  ::z++;
  cout << y << endl;
  return x + z;
}

int main() {
  int x, y = 10;
  char ch = 'B';
  x = fn(ch, y);
  cout << x << endl;
  cout << ::y << endl;
  cout << ::x / 2 << endl;
  cout << ::z << endl;
}
```

- 1. 作用域：_______________
- 2. 作用域：_______________
- 3. 作用域：_______________
- 4. 作用域：_______________
- 5. 作用域：_______________
- 6. 作用域：_______________
- 7. 作用域：_______________
- 8. 作用域：_______________
- 9. 作用域：_______________
- 10. 作用域：_______________
- 11. 作用域：_______________
- 12. 作用域：_______________

