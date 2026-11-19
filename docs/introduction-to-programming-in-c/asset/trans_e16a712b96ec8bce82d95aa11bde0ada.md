

```
Node* temp;
for (temp = ptr; temp != NULL; temp = temp -> nextPtr)
    cout << "User data value is " << temp -> x << endl;
}
```

```
int main () {
    Node* ptrToNode = NULL;
    Node a; // placeholder Node
    ptrToNode = a.putOneNode (ptrToNode, 'A');
    cout << "Character in Node is " << ptrToNode->getChar()
        << endl;
    ptrToNode = a.putOneNode (ptrToNode, 'B');
    cout << "Character in Node is " << ptrToNode->getChar()
        << endl;
    a.displayList (ptrToNode);
    return EXIT_SUCCESS;
}
```

当此程序运行时，用户终端的输出将为

```
Character in Node is A
Character in Node is B
User data value is B
User data value is A
```

这种链表被称为袋列表（Bag list），因为列表中的每个新条目都会被插入到列表顶部，而不考虑它与列表中任何其他条目的关系。以这种方式创建链表，类似于将一系列水果和蔬菜等物品随机放入纸袋中。

## 学生练习

- 1. 一名学生正在大学注册课程。大学的数据库保存两类信息。一类是课程（Courses），每门课程包含以下数据成员：课程名称（包含 25 个字符）、课程编号（int 类型）和课程注册人数（即当前已注册学生人数，另一个 int 类型）。此类需要默认构造函数和重载构造函数，以及用于检索每个数据成员的方法。另一类是学生（Student），包含以下数据成员：姓名（20 个字符）、在校年级（int 类型）和要注册的课程（对课程记录的引用或指针）。同样，此类需要默认构造函数和重载构造函数，以及用于检索和更新每个数据成员的方法。编写上述描述的这两个类。

- 2. 编写一个程序，实例化一个 Student 对象和一个 Course 对象，允许名为 Joe Jones、年级为 Senior（4）的学生注册课程 123“Advanced Programming”，注册人数为 15 名学生。此外，程序应显示所有注册信息，访问两个对象的内容。

- 3. 更新问题 2 中的程序，允许学生将其注册从课程 123 更改为课程 246“Quantum Physics”。程序应显示此新的注册信息，访问两个对象的内容。

- 4. 更新问题 2 和 3 中的程序，允许学生同时注册两门课程。程序还应显示学生的两个注册记录。

## 使用类的异常处理简介

由 C++ 语言标准定义的异常处理功能是一套全面的设施，出于两个原因，它适合用于生产程序。首先，它允许程序员声明特定于应用程序的异常。其次，它允许程序员通过使用 try、throw 和 catch 来指定从声明的异常中恢复的过程。与旧的 C 风格 assert 功能相比，这一功能有了显著改进，后者会在测试条件求值为假时立即导致 C 或 C++ 程序失败。C++ 异常处理设施的用法可以传播到多个调用或接口中，但本文将不讨论此主题。

异常语法由两部分组成。第一部分是类定义，旨在处理特定的命名异常。类名旨在作为异常的名称，如下面程序中的两个类定义所示。在该程序中，两个异常类分别名为 DivByZeroExcp 和 CinNotGoodExcp，它们被指定为普通基类，包含私有数据成员和公共方法，包括每个类的默认构造函数。

异常处理语法的第二部分位于程序的主代码中，该代码可能会遇到这些异常。该语法由关键字 try、throw 和 catch 标识。在下面 main 函数的 while 循环作用域中，我们看到一个 try 实例，它引入了该函数中测试异常的过程。测试过程位于 try 之后的内部作用域中，由一系列条件子句组成，每个子句均由关键字 if 引入。每个条件子句后跟一个 throw 关键字实例，其后跟要与该条件子句关联的异常类名称。

在接下来的编程示例中，如果 (!cin.good()) 条件求值为 True，则应抛出 CinNotGoodExcep() 过程；对于指定条件 (n2 == 0) 求值为 True，则应抛出 DivByZeroExcep() 过程。

在 if 和 throw 列表之后是一段代码序列，仅当所有这些条件均求值为 False 时才会执行。在该内部作用域结束后是一系列 catch 语句。除最后一条外，所有这些语句都包含要捕获的异常类名称。这个名称实际上是该类的一个对象实例化。例如，第一个 catch 包含 DivByZeroExcep 对象 EX 的实例化。随后的子作用域包含在遇到该异常时要执行的代码序列。对于对象 EX，首先调用 DivByZeroExcep 类的 putmsg 和 exp 方法，将消息传递给 EX 对象，然后将消息传回以在用户的主输出设备上显示。针对 CinNotGoodExcep 对象 CNG 的 catch 以相同方式构建。

最后一个 catch 后跟包含三个点（...）的圆括号，是该程序中处理异常的默认过程。此过程旨在捕获之前任何 catch 语句未覆盖的处理异常。最终 catch 过程不关联任何异常类。

```
#include <iostream>
using namespace std;
#include <string>
class DivByZeroExc {
private:
    char* Message;
public:
    DivByZeroExc ();
    char* exp () const;
    void putmsg (char* x);
};
DivByZeroExc::DivByZeroExc () { }
char* DivByZeroExc::exp () const { return Message; }
void DivByZeroExc::putmsg (char* x)
{ if (Message = new char [strlen(x) + 1])
    strcpy (Message, x); }

class CinNotGoodExc {
private:
    char* Msg;
public:
    CinNotGoodExc ();
    void EXCP ();
    void PUTMSG (char* x);
};
CinNotGoodExc::CinNotGoodExc () { }
void CinNotGoodExc::EXCP ()
{ cout << Msg << endl; }
void CinNotGoodExc::PUTMSG (char* x)
{ if (Msg = new char [strlen(x) + 1])
    strcpy (Msg, x); }

int main ()
{ int n1, n2;
  double ans;
  while ( cout << "Enter two integers (control-z to end) ",
          cin >> n1 >> n2, !cin.eof () )
  { try { if (!cin.good()) throw CinNotGoodExc ();
      if (n2 == 0) throw DivByZeroExc ();
      ans = double (n1) / n2;
      cout << "The quotient is: " << ans << endl; }
    catch (DivByZeroExc EX)
    { EX.putmsg ("Division by Zero not allowed.");
      cout << EX.exp() << endl; }
    catch (CinNotGoodExc CNG)
    { CNG.PUTMSG ("Invalid data value entered.");
      CNG.EXCP();
      cout << "Program terminating." << endl;
      return 2;
    catch (...)
    {
        cout << "Unexpected Exception occurred." << endl;
        cout << "Program Failure" << endl;
        return 1; }
    }
}
cout << "Program termination." << endl;
return 0;
}
```

本程序仅演示了一次 try-throw-catch 异常处理过程。但是，try、throw 和 catch 可以在应用程序中需要处理异常的任何位置使用。

当输入有效值时，程序的运行时交互如下：

```
Enter two integers (control-z to end) 123 234
The quotient is: 0.525641
```

当分母输入零值时，会出现以下交互：

```
Enter two integers (control-z to end) 2 0
Division by Zero not allowed.
```

此后，程序可以收集并保留程序中的当前数据值并优雅地关闭程序，或者程序可以放弃无效数据值并返回到 while 循环中的数据获取过程。

但是，当输入无效值时，会出现以下程序交互：

```
Enter two integers (control-z to end) abc asd
Invalid data value entered.
Program terminating.
```

我们终止此情况的程序处理，因为输入过程没有从 cin 对象的输入缓冲区中清除无效字符。如果程序流被定向回执行的主行，程序将产生一个无尽的

