

如果条件求值为 true，则结果为表达式 1 的值；如果求值为 false，则结果为表达式 2 的值。

## 试一试：将条件运算符与输出一起使用

条件运算符的常见用途是根据表达式的求值结果或变量的值来控制输出。您可以根据指定的条件，选择其中一个文本字符串来更改消息：

```
// Ex3_04.cpp
// The conditional operator selecting output
#include <iostream>
using std::cout;
using std::endl;

int main()
{
   int nCakes {1};       // Count of number of cakes

   cout << endl
      << "We have " << nCakes << " cake" << ((nCakes > 1) ? "s." : ".")
      << endl;

   ++nCakes;

   cout << endl
      << "We have " << nCakes << " cake" << ((nCakes > 1) ? "s." : ".")
      << endl;
   return 0;
}
```

该程序的输出如下：

```
We have 1 cake.
We have 2 cakes.
```

## 工作原理

首先创建初始值为 1 的 nCakes 变量；然后使用一条输出语句来显示蛋糕的数量。使用条件运算符的部分只需测试该变量，即可确定您有一个蛋糕还是多个蛋糕：

```
(nCakes > 1) ? "s." : ".")
```

如果 nCakes 大于 1，该表达式的求值结果为 "s."，否则为 "."。这样，您可以针对任意数量的蛋糕使用同一条输出语句，并获得语法正确的输出。示例中通过递增 nCakes 变量并重复输出语句来利用这一点。

还有许多其他场景可以应用这种机制；例如，在 "is" 和 "are" 之间进行选择。

## switch 语句

switch 语句允许您根据给定表达式的一组固定值从多个选项中进行选择。它的操作方式类似于物理旋转开关，您可以从多个选项中选择一个。一些洗衣机提供以这种方式为洗衣选择操作的功能。开关有多个可能的位置，例如棉质、羊毛、合成纤维等，您可以通过旋转旋钮指向所需选项来选择其中之一。

在 switch 语句中，选择由您指定的表达式的值确定。您通过一个或多个 case 值来定义可能的开关位置，如果 switch 表达式的值与特定 case 值相同，则选择该特定值。switch 中的每个可能选择都有一个 case 值，且所有 case 值必须互不相同。

switch 语句的一般形式如下：

```
switch(expression)
{
    case c1:
    // One or more statements for c1...
    break;
    case c2:
    // One or more statements for c2...
    break;
    // More case statements...
    default:
    // Statements for default case...
    break;
}
```

switch 和 case 都是关键字。c1、c2 等是整数常量，或者是编译器可以求值以生成整数常量的表达式；也就是说，不是必须在运行时执行的表达式。case 可以按任何顺序排列，且每个 case 值必须唯一，以便编译器能够区分它们。当 expression 求值为某个 case 值时，将执行该 case 语句之后的语句。

如果 switch 表达式的值与任何 case 值都不匹配，switch 会自动选择 default 情况。您可以省略 default 情况，在这种情况下，默认操作是不执行任何操作。

每个 case 语句末尾的 break 语句会导致执行在 case 语句执行后转移到 switch 块之后的语句。如果省略它，将执行下一个 case 的语句。default 情况末尾的 break 不是必须的，但包含它是个好主意，以便以后在 default 情况之后添加 case 语句时有所保障。让我们看看它的工作原理。

## 试一试：switch 语句

您可以通过以下示例了解 switch 语句的工作原理：

```
// Ex_05.cpp
// Using the switch statement
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   int choice {};   // Store selection value here

   cout << endl
        << "Your electronic recipe book is at your service." << endl
        << "You can choose from the following delicious dishes: "
        << endl
        << endl << "1 Boiled eggs"
        << endl << "2 Fried eggs"
        << endl << "3 Scrambled eggs"
        << endl << "4 Coddled eggs"
        << endl << endl << "Enter your selection number: ";
   cin >> choice;

   switch(choice)
   {
   case 1: cout << endl << "Boil some eggs." << endl;
           break;
   case 2: cout << endl << "Fry some eggs." << endl;
           break;
   case 3: cout << endl << "Scramble some eggs." << endl;
           break;
   case 4: cout << endl << "Coddle some eggs." << endl;
           break;
   default: cout << endl <<"You entered a wrong number, try raw eggs."
           << endl;
           break;
   }

   return 0;
}
```

## 工作原理

流输出语句显示输入选项，然后将选择号读入变量 choice。switch 语句在关键字 switch 后紧跟括号，其中指定的条件只是 choice。switch 中的可能选项用大括号括起来，并由 case 标签标识。case 标签是关键字 case，后跟与此选项对应的 choice 值，并以冒号结尾。

如您所见，特定 case 要执行的语句位于 case 标签末尾的冒号之后，并由 break 语句终止。break 会将执行转移到 switch 之后的语句。break 不是强制性的，但如果不包含它，执行将继续执行下一个 case 的语句，这通常不是您想要的。您可以通过从本示例中删除 break 语句并观察结果来演示这一点。

您可以将特定 case 要执行的语句放在大括号之间，有时这是必要的。例如，如果在 case 语句中创建变量，则必须包含大括号。以下语句会导致错误消息：

```
switch(choice)
{
    case 1:
        int count (2);
        cout << "Boil " << count
             << " eggs." << endl;
        // Code to do something with count...
        break;

    default:
        cout << endl <<"You entered a wrong number, try raw eggs." << endl;
        break;
}
```

因为 count 可能在 switch 块中未被初始化，所以您会收到以下错误消息：

```
error C2360: initialization of 'count' is skipped by 'default' label
```

您可以通过以下方式修复此问题：

```
switch(choice)
{
    case 1:
    {
        int count (2);
        cout << "Boil " << count
             << " eggs." << endl;
        // Code to do something with count...
        break;
    }

    default:
        cout << endl <<"You entered a wrong number, try raw eggs." << endl;
        break;
}
```

如果 choice 的值与任何 case 值都不匹配，将执行 default 标签之后的语句。default 情况不是必需的。如果没有 default 情况，且测试表达式的值与任何 case 都不匹配，则退出 switch，程序继续执行 switch 之后的下一条语句。

## 试一试：共享 case

switch 语句中的每个 case 表达式都必须是可在编译时求值的常量表达式，并且必须求值为唯一的整数值。没有两个 case 值可以相同，因为编译器无法知道对于特定值应执行哪个 case 语句；但是，不同的 case 不需要具有唯一操作。多个 case 可以共享相同的操作，如下所示：

```
// Ex3_06.cpp
// Multiple case actions
```

