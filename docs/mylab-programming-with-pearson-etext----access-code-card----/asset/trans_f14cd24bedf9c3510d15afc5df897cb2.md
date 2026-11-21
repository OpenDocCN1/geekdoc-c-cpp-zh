

> **常见编程错误 9.1**
> 构造函数可以调用类的其他成员函数，例如 set 或 get 函数，但由于构造函数正在初始化对象，数据成员可能尚未初始化。在数据成员被正确初始化之前使用它们可能会导致逻辑错误。

## C++11：使用列表初始化器调用构造函数

回顾第 4.10 节，C++11 现在提供了一种称为列表初始化器的统一初始化语法，可用于初始化任何变量。图 9.6 的第 11–13 行可以使用列表初始化器编写如下：

```
Time t2{ 2 }; // hour specified; minute and second defaulted
Time t3{ 21, 34 }; // hour and minute specified; second defaulted
Time t4{ 12, 25, 42 }; // hour, minute and second specified
```

or

```
Time t2 = { 2 }; // hour specified; minute and second defaulted
Time t3 = { 21, 34 }; // hour and minute specified; second defaulted
Time t4 = { 12, 25, 42 }; // hour, minute and second specified
```

不带 = 的形式更受推荐。

## C++11：重载构造函数和委托构造函数

第 6.18 节展示了如何重载函数。类的构造函数和成员函数也可以重载。重载构造函数通常允许使用不同类型和/或不同数量的参数来初始化对象。要重载构造函数，请在类定义中为每个版本的构造函数提供原型，并为每个重载版本提供单独的构造函数定义。这也适用于类的成员函数。

在图 9.4–9.6 中，带有三个参数的 Time 构造函数为每个参数提供了默认参数。我们本可以将该构造函数定义为以下原型的四个重载构造函数：

```
Time(); // default hour, minute and second to 0
// int: // initialize hour; default minute and second to 0
Time( int, int ); // initialize hour and minute; default second to 0
Time( int, int, int ); // initialize hour, minute and second
```

正如构造函数可以调用类的其他成员函数来执行任务一样，C++11 现在允许构造函数调用同一类中的其他构造函数。调用构造函数称为委托构造函数——它将其工作委托给另一个构造函数。当重载构造函数具有以前会定义在私有实用函数中并由所有构造函数调用的公共代码时，这很有用。

上面声明的四个 Time 构造函数中的前三个可以将工作委托给带有三个 int 参数的构造函数，并将 0 作为额外参数的默认值传递。为此，请使用带有类名称的成员初始化器，如下所示：

```
Time::Time()
   : Time( 0, 0, 0 ) // delegate to Time( int, int, int )
{ } // end constructor with no arguments
Time::Time( int hour )
   : Time( hour, 0, 0 ) // delegate to Time( int, int, int )
{ // end constructor with one argument

Time::Time( int hour, int minute )
   : Time( hour, minute, 0 ) // delegate to Time( int, int, int )
{ // end constructor with two arguments
```

## 9.6 析构函数

析构函数是另一种特殊成员函数。类的析构函数名称是波浪字符（~）后跟类名。这种命名约定具有直观吸引力，因为如我们在后面章节中将看到的，波浪运算符是按位取补运算符，从某种意义上说，析构函数是构造函数的补运算。析构函数不能指定参数或返回类型。

当对象被销毁时，类的析构函数会被隐式调用。例如，当程序执行离开实例化该对象的作用域时，对象会被销毁。析构函数本身并不实际释放对象的内存——它在对象内存被回收之前执行终止清理工作，以便内存可以重新用于存放新对象。

尽管目前为止介绍的类没有定义析构函数，但每个类都有一个析构函数。如果你没有显式定义析构函数，编译器会定义一个“空”析构函数。[注意：我们将看到，这种隐式创建的析构函数实际上会对通过组合（第 9.11 节）和继承（第 11 章）创建的类类型对象执行重要操作。] 在第 10 章中，我们将为包含动态分配内存（例如，用于数组和字符串）或使用其他系统资源（例如，我们在第 14 章中学习的磁盘文件）的对象的类适当构建析构函数。我们将在第 10 章讨论如何动态分配和释放内存。

## 9.7 何时调用构造函数和析构函数

构造函数和析构函数由编译器隐式调用。这些函数调用发生的顺序取决于执行进入和离开对象实例化所在作用域的顺序。通常，析构函数调用的顺序与相应的构造函数调用顺序相反，但如我们将在图 9.7–9.9 中看到的，对象的存储类会改变调用析构函数的顺序。

### 全局作用域中对象的构造函数和析构函数

在程序中任何其他函数（包括 main）开始执行之前，会为定义在全局作用域（也称为全局命名空间作用域）中的对象调用构造函数（尽管不同文件之间全局对象构造函数的执行顺序不保证）。相应的析构函数在 main 终止时调用。exit 函数强制程序立即终止，并且不执行局部对象的析构函数。exit 函数通常用于在发生致命不可恢复错误时终止程序。abort 函数与 exit 函数类似，但强制程序立即终止，而不允许调用任何对象的析构函数。abort 函数通常用于指示程序异常终止。（有关 exit 和 abort 函数的更多信息，请参见附录 F。）

### 局部对象的构造函数和析构函数

当执行到达定义局部对象的位置时，会调用该局部对象的构造函数——当执行离开对象的作用域（即定义该对象的块已执行完毕）时，会调用相应的析构函数。每次执行进入和离开对象的作用域时，都会调用局部对象的构造函数和析构函数。如果程序通过调用 exit 函数或 abort 函数终止，则不会为局部对象调用析构函数。

### 静态局部对象的构造函数和析构函数

静态局部对象的构造函数仅在执行首次到达定义该对象的位置时调用一次——相应的析构函数在 main 终止或程序调用 exit 函数时调用。全局对象和静态对象按创建顺序的逆序销毁。如果程序通过调用 abort 函数终止，则不会为静态对象调用析构函数。

### 演示何时调用构造函数和析构函数

图 9.7–9.9 的程序演示了在多个作用域中，不同存储类的 CreateAndDestroy 类（图 9.7 和图 9.8）对象调用构造函数和析构函数的顺序。CreateAndDestroy 类的每个对象都包含一个标识符（objectID）和一个字符串（message），它们在程序输出中用于标识对象（图 9.7，第 16–17 行）。这个机械示例纯粹出于教学目的。出于这个原因，图 9.8 中析构函数的第 19 行确定被销毁的对象是否具有 objectID 值 1 或 6（第 19 行），如果是，则输出一个换行符。这一行使程序的输出更易于跟踪。

```
1 // Fig. 9.7: CreateAndDestroy.h
2 // CreateAndDestroy class definition.
3 // Member functions defined in CreateAndDestroy.cpp.
4 #include <string>
5 using namespace std;
6
7 #ifndef CREATE_AND_DESTROY
8 #define CREATE_AND_DESTROY
9
10 class CreateAndDestroy
11 {
12 public:
13 CreateAndDestroy( int, string ); // constructor
14 ~CreateAndDestroy(); // destructor
15 private:
16 int objectID; // ID number for object
17 string message; // message describing object
18 }; // end class CreateAndDestroy
19
20 #endif
```

图 9.7 | CreateAndDestroy 类定义。

