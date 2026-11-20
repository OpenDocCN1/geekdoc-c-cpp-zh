
一旦发现非数字字符，就完成了，因此，在第二个循环之后，你返回变量 value 的值。你几乎已经完成了整个程序。你只需要一个 main() 函数来读取输入并驱动整个过程。

## 组装程序

你可以将 #include 语句放在一起，并在程序开头汇总本程序中使用的所有函数的原型：

```cpp
// Ex6_10.cpp
// A program to implement a calculator

#include <iostream>    // For stream input/output
#include <cstdlib>     // For the exit() function
#include <cctype>      //
#include <cctype>      // For the isdigit() function
using std::cout;
using std::cin;
using std::endl;
using std::istream;

void eatspaces(char* str);     // Function to eliminate blanks
double expr(char* str);        // Function evaluating an expression
double term(char* str, int& index); // Function analyzing a term
double number(char* str, int& index); // Function to recognize a number

const int MAX(80);             // Maximum expression length,
                               // including '\0'
```

![](img/285328c3dc38864544b261ce1963585c_371_0.png)

你还定义了一个全局变量 MAX，它是程序处理的表达式中的最大字符数（包括终止字符 '\0'）。

现在，你可以添加 main() 函数的定义，这样你的程序就完成了。main() 函数应读取一个字符串，如果为空则退出；否则，调用函数 expr() 来计算输入并显示结果。这个过程应该无限重复。这听起来不太困难，让我们试一下。

![](img/285328c3dc38864544b261ce1963585c_371_1.png)

```cpp
int main()
{
   char buffer[MAX] = {0};   // Input area for expression to be evaluated

   cout << endl
        << "Welcome to your friendly calculator."
        << endl
        << "Enter an expression, or an empty line to quit."
        << endl;

   for(;;)
   {
       cin.getline(buffer, sizeof buffer);    // Read an input line
       eatspaces(buffer);                     // Remove blanks from input
       if(!buffer[0])                         // Empty line ends calculator
           return 0;
       cout << "its value is " << expr(buffer)   // Output value of expression
            << endl << endl;
   }
}
```

代码片段 Ex6_10.cpp

## 函数的工作原理

在 main() 中，你设置了 char 数组 buffer 以接受最多 80 个字符长的表达式（包括字符串终止字符）。表达式在无限的 for 循环中使用 getline() 输入函数读取，在获得输入后，通过调用函数 eatspaces() 从字符串中删除空格。

函数 main() 提供的所有其他内容都在循环中。它们是检查空字符串（仅由空字符 '\0' 组成），如果是这种情况，程序结束；以及输出由函数 expr() 生成的字符串的值。

输入所有函数后，你应该得到类似于以下的输出：

```
2 * 35        = 70
2/3 + 3/4 + 4/5 + 5/6 + 6/7    = 3.90714
1 + 2.5 = 2.5*2.5 + 2.5*2.5*2.5    = 25.375
```

你可以输入任意多个计算，当你不想继续时，只需按 Enter 键结束程序。

## 扩展程序

既然你已经有了一个可用的计算器，可以开始考虑扩展它。能够处理表达式中的括号不是很好吗？这难道不困难，是吗？让我们试一下。

考虑一下表达式中可能出现的括号内的内容与你迄今所做的表达式分析之间的关系。看看你想要处理的表达式示例：

```
2*(3 + 4) / 6 - (5 + 6) / (7 + 8)
```

请注意，括号中的表达式始终构成你原来术语中的一项。无论你想出什么样的计算，这始终成立。事实上，如果你能将括号内表达式的值代回原始字符串，你就会得到一个已经可以处理的东西。这表明了一种处理括号的可能方法。你可能可以将括号中的表达式视为另一个数字，并修改函数 number() 来解析括号中出现的任何内容的值。

这听起来是个好主意，但“解析”括号中的表达式需要一些思考：成功的关键在于此处使用的术语。出现在括号内的表达式是一个完整表达式的绝佳示例，而你已经拥有 expr() 函数，它将返回表达式的值。如果你能让 number() 函数弄清楚括号中的内容是什么并从字符串中提取它们，你可以将结果子字符串传递给 expr() 函数，这样递归就会大大简化问题。而且，你不需要担心嵌套括号。因为任何一组括号都包含你定义的表达式，所以它们会自动得到处理。递归再次获胜。

尝试重写 number() 函数以识别括号之间的表达式。

![](img/285328c3dc38864544b261ce1963585c_373_0.png)

```cpp
// Function to recognize an expression in parentheses
// or a number in a string
double number(char* str, int& index)
{
    double value(0.0);    // Store the resulting value

    if(*(str + index) == '('    // Start of parentheses
    {
        char* psubstr(nullptr);    // Pointer for substring
        psubstr = extract(str, ++index);    // Extract substring in brackets
        value = expr(psubstr);    // Get the value of the substring
        delete[] psubstr;    // Clean up the free store
        return value;    // Return substring value
    }

    // There must be at least one digit...
    if(!isdigit(*(str + index)))
    {   // There's no digits so input is junk...
        cout << endl
             << "Arrghh!*#! There's an error"
             << endl;
        exit(1);
    }

    while(isdigit(*(str + index)))    // Loop accumulating leading digits
        value = 10*value + *(str + index++) - '0';
    if(*(str + index) == '.')    // Not a digit when we get to here
        // so check for decimal point
    return value;                                // and if not, return value
    double factor(1.0);                          // Factor for decimal places
    while(isdigit(*(str + index)))            // Loop as long as we have digits
    {
        factor *= 0.1;                           // Decrease factor by factor of 10
        value = value + (*(str + index) - '0')*factor; // Add decimal place
    }                                            //
    return value;                                // On loop exit we are done
// code snippet Ex6_10Extended.cpp
```

这还不完整，因为你仍然需要 extract() 函数，但你稍后会修复它。

## 函数的工作原理

看看为了支持括号改动了多少。我想这有点作弊，因为你使用了一个尚未编写的函数（extract()），但只需一个额外的函数，你就可以获得任意多层的嵌套括号。这真是锦上添花，全都归功于递归的神奇之处！

函数 number() 现在做的第一件事是测试左括号。如果找到一个，它会调用另一个函数 extract() 从原始字符串中提取括号之间的子字符串。这个新子字符串的地址存储在指针 psubstr 中，因此通过将此指针作为参数传递，将 expr() 函数应用于子字符串。结果存储在 value 中，在释放 extract() 函数中在自由存储区分配的内存后（正如你最终会实现的那样），你将返回子字符串获得的值，就好像它是一个常规数字。当然，如果一开始就没有左括号，函数 number() 将完全按以前的方式继续。

## 提取子字符串

你现在需要编写函数 extract()。这并不困难，但也并非易事。主要的复杂之处在于，括号内的表达式也可能包含其他括号，因此你不能只查找找到的第一个右括号。你还必须注意更多的左括号，并且对于找到的每一个左括号，忽略对应的右括号。你可以通过在过程中维护左括号计数来做到这一点，每找到一个左括号就将计数加一。如果左括号计数不为零，则每找到一个右括号就将计数减一。当然，如果左括号计数为零且找到一个右括号，则你已到达子字符串的末尾。提取带括号子字符串的机制如图 6-8 所示。
