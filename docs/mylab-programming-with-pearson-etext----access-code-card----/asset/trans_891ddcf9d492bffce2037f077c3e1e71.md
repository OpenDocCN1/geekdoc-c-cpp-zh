

包含函数上次执行完成时所具有的值。以下语句将局部变量 count 声明为 static 并将其初始化为 1：

```
static unsigned int count = 1;
```

所有静态存储期的数值型变量默认初始化为零，但显式初始化所有变量仍然是良好的编程实践。

存储类说明符 extern 和 static 在显式应用于外部标识符（如全局变量和全局函数名）时具有特殊含义。在附录 F，“C 传统代码主题”中，我们讨论将 extern 和 static 与外部标识符及多源文件程序一起使用。

## 6.11 作用域规则

程序中可以使用标识符的部分称为其作用域。例如，当我们在块中声明局部变量时，只能在该块及其嵌套块中引用该变量。本节讨论块作用域、函数作用域、全局命名空间作用域和函数原型作用域。稍后我们将介绍另外两种作用域——类作用域（第 9 章）和命名空间作用域（第 23 章）。

### 块作用域

在块内声明的标识符具有块作用域，其范围从标识符的声明处开始，到声明该标识符的块的终止右大括号 (}) 处结束。局部变量具有块作用域，函数参数亦然。任何块都可以包含变量声明。当块嵌套且外部块中的标识符与内部块中的标识符同名时，外部块中的标识符会被“隐藏”，直到内部块结束。内部块“看到”其自身局部标识符的值，而非封闭块中同名标识符的值。声明为 static 的局部变量仍然具有块作用域，尽管它们从程序开始执行时就存在。存储持续时间不影响标识符的作用域。

> **常见编程错误 6.7**
> 在内部块中意外使用与外部块中标识符相同的名称，而实际上你希望外部块中的标识符在整个内部块期间保持活动状态，这通常是一个逻辑错误。

> **错误预防提示 6.6**
> 避免使用隐藏外部作用域中名称的变量名。

### 函数作用域

标签（后跟冒号的标识符，例如 start: 或 switch 语句中的 case 标签）是唯一具有函数作用域的标识符。标签可以在其出现的函数中的任何位置使用，但不能在函数体外部引用。

### 全局命名空间作用域

在任何函数或类之外声明的标识符具有全局命名空间作用域。从声明该标识符的位置开始直到文件结束，该标识符在所有函数中均“已知”。放置在函数之外的全局变量、函数定义和函数原型均具有全局命名空间作用域。

### 函数原型作用域

唯一具有函数原型作用域的标识符是函数原型参数列表中使用的标识符。如前所述，函数原型不要求参数列表中有名称——只需要类型。函数原型参数列表中出现的名称会被编译器忽略。函数原型中使用的标识符可以在程序的其他位置重复使用，而不会产生歧义。

### 作用域演示

图 6.13 的程序演示了全局变量、自动局部变量和静态局部变量的作用域问题。第 10 行声明并将全局变量 x 初始化为 1。在任何声明名为 x 的变量的块（或函数）中，此全局变量均被隐藏。在 main 中，第 14 行显示全局变量 x 的值。第 16 行声明局部变量 x 并将其初始化为 5。第 18 行输出此变量，以显示全局 x 在 main 中被隐藏。接下来，第 20–24 行在 main 中定义一个新块，其中另一个局部变量 x 被初始化为 7（第 21 行）。第 23 行输出此变量，以显示它隐藏了 main 的外部块中的 x 以及全局 x。当块退出时，值为 7 的变量 x 会自动销毁。接下来，第 26 行输出 main 外部块中的局部变量 x，以显示它不再被隐藏。

```
// Fig. 6.13: fig06_13.cpp
// Scoping example.
#include <iostream>
using namespace std;

void useLocal(); // function prototype
void useStaticLocal(); // function prototype
void useGlobal(); // function prototype

int x = 1; // global variable

int main()
{
   cout << "global x in main is " << x << endl;

   int x = 5; // local variable to main

   cout << "local x in main's outer scope is " << x << endl;

   { // start new scope
      int x = 7; // hides both x in outer scope and global x

      cout << "local x in main's inner scope is " << x << endl;
   } // end new scope
   cout << "local x in main's outer scope is " << x << endl;

   useLocal(); // useLocal has local x
   useStaticLocal(); // useStaticLocal has static local x
   useGlobal(); // useGlobal uses global x
   useLocal(); // useLocal reinitializes its local x
   useStaticLocal(); // static local x retains its prior value
   useGlobal(); // global x also retains its prior value

   cout << "\n\nlocal x in main is " << x << endl;
} // end main

// useLocal reinitializes local variable x during each call
void useLocal()
{
   int x = 25; // initialized each time useLocal is called

   cout << "\nlocal x is " << x << " on entering useLocal" << endl;
   ++x;
   cout << "local x is " << x << " on exiting useLocal" << endl;
} // end function useLocal

// useStaticLocal initializes static local variable x only the
// first time the function is called; value of x is saved
// between calls to this function
void useStaticLocal()
{
   static int x = 50; // initialized first time useStaticLocal is called

   cout << "\nlocal static x is " << x << " on entering useStaticLocal"
      << endl;
   ++x;
   cout << "local static x is " << x << " on exiting useStaticLocal"
      << endl;
} // end function useStaticLocal

// useGlobal modifies global variable x during each call
void useGlobal()
{
   cout << "\nglobal x is " << x << " on entering useGlobal" << endl;
   x *= 10;
   cout << "global x is " << x << " on exiting useGlobal" << endl;
} // end function useGlobal
```

main 中的全局 x 是 1
main 外部作用域中的局部 x 是 5
main 内部作用域中的局部 x 是 7
main 外部作用域中的局部 x 是 5
进入 useLocal 时的局部 x 是 25
退出 useLocal 时的局部 x 是 26
进入 useStaticLocal 时的局部静态 x 是 50
退出 useStaticLocal 时的局部静态 x 是 51
进入 useGlobal 时的全局 x 是 1
退出 useGlobal 时的全局 x 是 10
进入 useLocal 时的局部 x 是 25
退出 useLocal 时的局部 x 是 26
进入 useStaticLocal 时的局部静态 x 是 51
退出 useStaticLocal 时的局部静态 x 是 52
进入 useGlobal 时的全局 x 是 10
退出 useGlobal 时的全局 x 是 100
main 中的局部 x 是 5

![](img/0310f3cd20c160f0738f75124d000f05_266_0.png)

为了演示其他作用域，程序定义了三个函数，每个函数均不接受参数且不返回任何内容。函数 useLocal（第 39–46 行）声明自动变量 x（第 41 行）并将其初始化为 25。当程序调用 useLocal 时，函数打印该变量，将其递增，然后再次打印，之后才将程序控制权返回给调用者。每次程序调用此函数时，函数都会重新创建自动变量 x 并将其重新初始化为 25。

函数 useStaticLocal（第 51–60 行）声明静态变量 x 并将其初始化为 50。声明为 static 的局部变量即使在超出作用域时（即声明它们的函数未执行时）也会保留其值。当程序调用 useStaticLocal 时，函数打印 x，将其递增，然后再次打印，之后才将程序控制权返回给调用者。在下一次调用此函数时，静态局部变量 x 包含值 51。第 53 行的初始化仅发生一次——即首次调用 useStaticLocal 时。

函数 useGlobal（第 63–68 行）不声明任何变量。因此，当它引用变量 x 时，使用的是全局 x（第 10 行，位于 main 之前）。当程序调用 useGlobal 时，函数打印全局变量 x，将其乘以 10，然后再次打印，之后才将程序控制权返回给调用者。下次程序调用 useGlobal 时，全局变量具有其修改后的值 10。在分别执行两次函数 useLocal、useStaticLocal 和 useGlobal 后，程序再次打印 main 中的局部变量 x，以显示这些函数调用均未修改 main 中 x 的值，因为这些函数均引用了其他作用域中的变量。

## 6.12 函数调用栈和激活记录

要了解 C++ 如何执行函数调用，我们首先需要考虑一种称为栈的数据结构（即相关数据项的集合）。可以将栈视为类似于一堆盘子。当将盘子放在堆中时，通常将其放在顶部——称为将盘子压入栈中。同样，当从堆中移除盘子时，通常从顶部移除——称为将盘子弹出栈。栈被称为后进先出（LIFO）数据结构——最后压入（插入）栈的项目是第一个从栈中弹出（移除）的项目。

