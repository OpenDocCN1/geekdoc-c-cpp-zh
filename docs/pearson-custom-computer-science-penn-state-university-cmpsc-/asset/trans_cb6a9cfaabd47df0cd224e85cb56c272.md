

## 函数

- 主题
- 1 软件工程聚焦：模块化编程 9 返回布尔值
- 2 定义和调用函数 10 局部变量和全局变量
- 3 函数原型 11 静态局部变量
- 4 向函数传送数据 12 默认参数
- 5 按值传递数据 13 使用引用变量作为参数
- 6 软件工程聚焦：在菜单驱动程序中使用函数 14 重载函数
- 7 return 语句 15 exit() 函数
- 8 从函数返回值 16 桩和驱动程序

### 1 软件工程聚焦：模块化编程

概念：程序可以分解为可管理的函数。

函数是执行特定任务的一组语句。到目前为止，你以两种方式体验过函数：(1) 你在编写的每个程序中都创建了一个名为 main 的函数，(2) 你使用过诸如 pow 和 sqrt 这样的库函数。在本章中，你将学习如何创建可以像库函数一样使用的自定义函数。

函数通常用于将问题分解为小的可管理的片段。与其编写一个包含解决问题所需所有语句的长函数，不如编写多个小函数，每个函数解决问题的特定部分。然后可以按所需顺序执行这些小函数来解决问题。这种方法有时被称为分治法，因为大问题被分解为几个易于解决的小问题。图 1 通过比较两个程序来说明这一想法：一个使用包含解决问题所需所有语句的长复杂函数，另一个将问题分解为较小的问题，每个问题由单独的函数处理。

### 图 1

![](img/ea048bc65e8ee21d98a0fbb890f80641_305_0.png)

编写函数的另一个原因是它们可以简化程序。如果程序中多个位置执行特定任务，可以编写一个函数来执行该任务，然后在需要时随时执行。使用函数的这种好处称为代码复用，因为你编写一次执行任务的代码，然后在每次需要执行该任务时重复使用它。

### 2 定义和调用函数

> 概念：函数调用是导致函数执行的语句。函数定义包含构成函数的语句。

创建函数时，必须编写其定义。所有函数定义都包含以下部分：

- **返回类型：** 函数可以向执行它的程序部分发送一个值。返回类型是从函数发送的值的数据类型。
- **名称：** 应该为每个函数赋予描述性名称。通常，适用于变量名的规则也适用于函数名。
- **参数列表：** 程序可以向函数发送数据。参数列表是保存传递给函数的值的变量列表。
- **函数体：** 函数体是执行函数操作的语句集合。它们被包含在一组花括号中。

### 图 2

![](img/ea048bc65e8ee21d98a0fbb890f80641_306_0.png)

定义中读作 int main() 的行称为函数头。

### void 函数

你已经知道函数可以返回一个值。你在本教材中看到的所有程序中的 main 函数都声明向操作系统返回一个 int 值。return 0; 语句在 main 函数执行完毕时导致返回值 0。

然而，并非所有函数都需要返回一个值。有些函数只是执行一条或多条语句，然后终止。这些被称为 void 函数。下面的 displayMessage 函数就是一个示例。

```
void displayMessage()
{
    cout << "Hello from the function displayMessage.\n";
}
```

该函数的名称为 displayMessage。这个名称表明了函数的功能：它显示一条消息。你应始终为函数命名以反映其用途。请注意，该函数的返回类型为 void。这意味着该函数不会向执行它的程序部分返回一个值。还要注意，该函数没有 return 语句。它只是在屏幕上显示一条消息然后退出。

### 调用函数

当函数被调用时，它会被执行。main 函数在程序启动时自动调用，但所有其他函数都必须通过函数调用语句来执行。当函数被调用时，程序会跳转到该函数并执行其函数体中的语句。让我们来看看程序 1，它包含两个函数：main 和 displayMessage。

```
Program 1

// This program has two functions: main and displayMessage
#include <iostream>
using namespace std;

//***************************************************************
// Definition of function displayMessage *
// This function displays a greeting. *
//***************************************************************

void displayMessage()
{
   cout << "Hello from the function displayMessage.\n";
}

//***************************************************************
// Function main *
//***************************************************************

int main()
{
   cout << "Hello from main.\n";
   displayMessage();
   cout << "Back in function main again.\n";
   return 0;
}
```

```
Program Output

Hello from main.
Hello from the function displayMessage.
Back in function main again.
```

函数 displayMessage 由第 22 行的以下语句调用：
displayMessage();

该语句是函数调用。它只是函数名后跟一组括号和一个分号。让我们将其与函数头进行比较：

- 函数头 -------> void displayMessage()
- 函数调用 ---------> displayMessage();

函数头是函数定义的一部分。它声明了函数的返回类型、名称和参数列表。它不以分号结尾，因为函数体的定义紧随其后。

函数调用是执行函数的语句，因此像所有其他 C++ 语句一样以分号结尾。函数调用中未列出返回类型，并且，如果程序没有向函数传递数据，则括号保持为空。

> 注意：本章后面你将看到如何通过在括号内列出数据来将数据传递给函数。

尽管程序从 main 开始执行，但函数 displayMessage 首先被定义。这是因为编译器在调用函数之前必须知道函数的返回类型、参数的数量以及每个参数的类型。确保编译器知道这些信息的一种方法是将函数定义放在对该函数的所有调用之前。（稍后你将看到一种替代的、首选的方法来完成此操作。）

> 注意：你应始终通过编写描述函数功能的注释来记录你的函数。这些注释应出现在函数定义之前。

观察程序 1 的流程。它当然从函数 main 开始。当遇到对 displayMessage 的调用时，程序会跳转到该函数并执行其语句。一旦 displayMessage 执行完毕，程序就会跳回函数 main 并从函数调用之后的行继续。图 3 说明了这一点。

![](img/ea048bc65e8ee21d98a0fbb890f80641_308_0.png)

函数调用语句可用于循环、if 语句和 switch 语句等控制结构中。程序 2 将 displayMessage 函数调用放在循环内部。

### 程序 2

```
// The function displayMessage is repeatedly called from a loop.
#include <iostream>
using namespace std;

//***************************************************************
// Definition of function displayMessage *
// This function displays a greeting. *
//***************************************************************
void displayMessage()
{
    cout << "Hello from the function displayMessage.\n";
}

//***************************************************************
// Function main *
//***************************************************************
int main()
{
    cout << "Hello from main.\n";
    for (int count = 0; count < 5; count++)
        displayMessage(); // Call displayMessage
    cout << "Back in function main again.\n";
    return 0;
}
```

### 程序输出

Hello from main.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Back in function main again.

程序中可以有许多函数和函数调用。程序 3 有三个函数：main、first 和 second。

### 程序 3

```
// This program has three functions: main, first, and second.
#include <iostream>
using namespace std;

