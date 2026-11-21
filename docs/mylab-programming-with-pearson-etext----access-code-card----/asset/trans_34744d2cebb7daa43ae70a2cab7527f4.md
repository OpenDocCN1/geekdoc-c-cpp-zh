

将元素压入 doubleStack
1.1 2.2 3.3 4.4 5.5
从 doubleStack 弹出元素
5.5 4.4 3.3 2.2 1.1
栈为空。无法弹出。
将元素压入 intStack
1 2 3 4 5 6 7 8 9 10
从 intStack 弹出元素
10 9 8 7 6 5 4 3 2 1
栈为空。无法弹出。

图 18.2 | Stack 类模板测试程序。（第 3 部分，共 3 部分。）

第 34 行使用以下声明实例化 Stack<int>：

```
Stack< int > intStack;
```

（读作“intStack 是 int 的 Stack”）。第 41–45 行反复调用 push（第 43 行）将值放入 intStack，然后第 50–54 行反复调用 top 和 pop 从 intStack 中移除值，直到其为空。再次注意，输出中的值以后进先出顺序弹出。

## 18.3 操作类模板特例化对象的函数模板

请注意，图 18.2 中函数 main 的代码，对第 9–32 行的 doubleStack 操作和第 34–56 行的 intStack 操作几乎是相同的。这提供了另一个使用函数模板的机会。图 18.3 定义了函数模板 testStack（第 10–39 行），以执行与图 18.2 中 main 相同的任务——将一系列值压入 Stack<T>，并从 Stack<T> 弹出这些值。

```
// Fig. 18.3: fig18_03.cpp
// Passing a Stack template object
// to a function template.
#include <iostream>
#include <string>
#include "Stack.h" // Stack class template definition
using namespace std;
// function template to manipulate Stack< T >
template< typename T >
void testStack( Stack< T > &theStack, // reference to Stack< T >
    const T &value, // initial value to push
    const T &increment, // increment for subsequent values
    size_t size, // number of items to push
    const string &stackName ) // name of the Stack< T > object
{
```

图 18.3 | 将 Stack 模板对象传递给函数模板。（第 1 部分，共 2 部分。）

```
18 cout << "\nPushing elements onto " << stackName << '\n';
19 T pushValue = value;
20
21 // push element onto Stack
22 for ( size_t i = 0; i < size; ++i ) {
23 theStack.push( pushValue ); // push element onto Stack
24 cout << pushValue << ' ';
25 pushValue += increment;
26 }
27 } // end while

28 cout << "\n\nPopping elements from " << stackName << '\n';
29
30 // pop elements from Stack
31 while ( theStack.isEmpty() ) // loop while Stack is not empty
32 {
33 cout << theStack.top() << ' ';
34 theStack.pop(); // remove top element
35 } // end while

36 cout << "\nStack is empty. Cannot pop." << endl;
37 } // end function template testStack

38
39 int main()
40 {
41 Stack< double > doubleStack;
42 const size_t doubleStackSize = 5;
43 testStack( doubleStack, 1.1, 1.1, doubleStackSize, "doubleStack" );
44
45 Stack< int > intStack;
46 const size_t intStackSize = 10;
47 testStack( intStack, 1, 1, intStackSize, "intStack" );
48 } // end main
```

将元素压入 doubleStack
1.1 2.2 3.3 4.4 5.5
从 doubleStack 弹出元素
5.5 4.4 3.3 2.2 1.1
栈为空。无法弹出。
将元素压入 intStack
1 2 3 4 5 6 7 8 9 10
从 intStack 弹出元素
10 9 8 7 6 5 4 3 2 1
栈为空。无法弹出。

图 18.3 | 将 Stack 模板对象传递给函数模板。（第 2 部分，共 2 部分）

函数模板 testStack 使用 T（在第 10 行指定）来表示 Stack<T> 中存储的数据类型。该函数模板接受五个参数（第 12–16 行）：

- 要操作的 Stack<T>
- 类型 T 的值，将作为第一个值压入 Stack<T>
- 类型 T 的值，用于递增压入 Stack<T> 的值
- 要压入 Stack<T> 的元素数量
- 表示 Stack<T> 对象名称的字符串，用于输出

函数 main（第 41–50 行）实例化一个名为 doubleStack 的 Stack<double> 类型对象（第 43 行）和一个名为 intStack 的 Stack<int> 类型对象（第 47 行），并在第 45 行和第 49 行使用这些对象。编译器根据用于实例化函数第一个参数的类型（即用于实例化 doubleStack 或 intStack 的类型）推断 testStack 中 T 的类型。

## 18.4 非类型参数

第 18.2 节的类模板 Stack 在其模板声明中仅使用了一个类型参数（图 18.1，第 7 行）。也可以使用非类型模板参数，它们可以有默认参数并被视为常量。例如，C++ 标准的 array 类模板以以下模板声明开始：

```
template < class T, size_t N >
```

（回顾，关键字 class 和 typename 在模板声明中可以互换。）

因此，诸如以下的声明：

```
array< double, 100 > salesFigures;
```

创建一个包含 100 个 double 元素的类模板特例化数组，然后使用它来实例化对象 salesFigures。array 类模板封装了一个内置数组。当你创建 array 类模板特例化时，数组的内置数组数据成员具有声明中指定的类型和大小——在前面的示例中，它将是一个包含 100 个 double 值的内置数组。

## 18.5 模板类型参数的默认参数

此外，类型参数可以指定默认类型参数。例如，C++ 标准的 stack 容器适配器类模板以以下内容开始：

```
template < class T, class Container = deque < T > >
```

这指定 stack 默认使用 deque 来存储类型 T 的栈元素。以下声明

```
stack < int > values;
```

创建一个 int 的栈类模板特例化（在幕后），并使用它来实例化名为 values 的对象。栈的元素存储在 deque<int> 中。

默认类型参数必须是模板类型参数列表中最右侧（尾随）的参数。当使用两个或多个默认参数实例化模板时，如果省略的参数不是最右侧的，那么其右侧的所有类型参数也必须省略。从 C++11 开始，你现在可以在函数模板中为模板类型参数使用默认类型参数。

## 18.6 重载函数模板

函数模板与重载密切相关。在第 6.19 节中，你了解到，当重载函数对不同类型的数据执行相同操作时，可以使用函数模板以更紧凑、更方便的方式表达。然后，你可以编写使用不同类型参数的函数调用，并让编译器生成单独的函数模板特例化来恰当地处理每个函数调用。从给定函数模板生成的函数模板特例化都具有相同的名称，因此编译器使用重载解析来调用适当的函数。

你也可以重载函数模板。例如，你可以提供指定相同函数名但不同函数参数的其他函数模板。函数模板还可以通过提供具有相同函数名但不同函数参数的非模板函数来重载。

### 重载函数的匹配过程

编译器执行匹配过程以确定调用函数时调用哪个函数。它既查看现有函数，也查看函数模板，以定位函数或生成函数模板特例化，其函数名和参数类型与函数调用一致。如果没有匹配项，编译器会发出错误消息。如果针对函数调用有多个匹配项，编译器会尝试确定最佳匹配。如果有多个最佳匹配，则调用存在歧义，编译器会发出错误消息。2

## 18.7 总结

本章讨论了类模板和类模板特例化。我们使用类模板创建了一组相关的类模板特例化，每个特例化对不同的数据类型执行相同的处理。我们讨论了非类型模板参数。我们还讨论了如何重载函数模板以创建自定义版本，以不同于其他函数模板特例化的方式处理特定数据类型的处理。在下一章中，我们将演示如何创建自己的自定义模板化动态数据结构，包括链表、栈、队列和二叉树。

2. 编译器解析函数调用的过程很复杂。完整详情在 C++ 标准的第 13.3.3 节中讨论。

## 摘要

### 第 18.1 节 简介

- 模板使我们能够指定一系列相关（重载）函数——称为函数模板特例化（第 766 页）——或一系列相关类——称为类模板特例化（第 766 页）。

### 第 18.2 节 类模板

- 类模板提供了以泛型方式描述类并实例化该泛型类的类型特定版本的类。

