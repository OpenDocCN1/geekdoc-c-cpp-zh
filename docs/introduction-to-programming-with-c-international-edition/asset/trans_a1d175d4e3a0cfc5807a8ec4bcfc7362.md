

清单 12.11 给出了程序。

## 清单 12.11 EvaluateExpression.cpp

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <cctype>
#include "ImprovedStack.h"

using namespace std;

// Split an expression into numbers, operators, and parentheses
vector<string> split(const string& expression);

// Evaluate an expression and return the result
int evaluateExpression(const string& expression);

// Perform an operation
void processAnOperator(
Stack<int>& operandStack, Stack<char>& operatorStack);

int main()
{
string expression;
cout << "Enter an expression: ";
getline(cin, expression);

cout << expression << " = "
<< evaluateExpression(expression) << endl;

return 0;
}

vector<string> split(const string& expression)
{
vector<string> v; // A vector to store split items as strings
string numberString; // A numeric string

for (unsigned i = 0; i < expression.length(); i++)
{
if (isdigit(expression[i]))
numberString.append(1, expression[i]); // Append a digit
else
{
if (numberString.size() > 0)
{
v.push_back(numberString); // Store the numeric string
numberString.erase(); // Empty the numeric string
}

if (isspace(expression[i]))
{
string s;
s.append(1, expression[i]);
v.push_back(s); // Store an operator and parenthesis
}
}
}
// Store the last numeric string
if (numberString.size() > 0)
v.push_back(numberString);
return v;
}

// Evaluate an expression
int evaluateExpression(const string& expression)
{
// Create operandStack to store operands
Stack<int> operandStack;

// Create operatorStack to store operators
Stack<char> operatorStack;

// Extract operands and operators
vector<string> tokens = split(expression);

// Phase 1: Scan tokens
for (unsigned i = 0; i < tokens.size(); i++)
if (tokens[i][0] == '+' || tokens[i][0] == '-')
{
// Process all +, -, *, / in the top of the operator stack
while ((!operatorStack.empty() && operatorStack.peek() == '+')
|| (operatorStack.peek() == '-' || operatorStack.peek() == '*'
|| operatorStack.peek() == '/'))
{
processAnOperator(operandStack, operatorStack);
}

// Push the + or - operator into the operator stack
operatorStack.push(tokens[i][0]);
}
else if (tokens[i][0] == '*' || tokens[i][0] == '/')
{
// Process all *, / in the top of the operator stack
while ((!operatorStack.empty() && operatorStack.peek() == '*'
|| operatorStack.peek() == '/'))
{
processAnOperator(operandStack, operatorStack);
}

// Push the * or / operator into the operator stack
operatorStack.push(tokens[i][0]);
}
else if (tokens[i][0] == '(')
{
operatorStack.push('('); // Push '(' to stack
}
else if (tokens[i][0] == ')')
{
// Process all the operators in the stack until seeing '('
while (operatorStack.peek() != '(')
{
processAnOperator(operandStack, operatorStack);
}

operatorStack.pop(); // Pop the '(' symbol from the stack
}
else
{ // An operand scanned. Push an operand to the stack as integer
operandStack.push(atoi(tokens[i].c_str())); // an operand scanned
}
}
// Phase 2: process all the remaining operators in the stack
while (!operatorStack.empty())
{
processAnOperator(operandStack, operatorStack); // clear operatorStack
}

// Return the result
return operandStack.pop(); // return result
}

// Process one operator: Take an operator from operatorStack and
// apply it on the operands in the operandStack
void processAnOperator(
Stack<int>& operandStack, Stack<char>& operatorStack)
{
char op = operatorStack.pop();
int op1 = operandStack.pop();
int op2 = operandStack.pop();
if (op == '+')
operandStack.push(op2 + op1); // process +
else if (op == '-')
operandStack.push(op2 - op1); // process -
else if (op == '*')
operandStack.push(op2 * op1); // process *
else // if (op == '/')
operandStack.push(op2 / op1); // process /
}
```

存储最后一个数字

操作数栈

运算符栈

拆分表达式

扫描每个标记

扫描到 + 或 -

扫描到 * 或 /

扫描到 (

扫描到 )

![](img/a3e51f581794c1a71fc8822a36605679_505_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_505_1.png)

程序将表达式作为字符串读取（第 23 行），并调用 evaluateExpression 函数（第 26 行）来求值表达式。

evaluateExpression 函数创建两个栈 operandStack 和 operatorStack（第 68、71 行），并调用 split 函数从表达式中提取数字、运算符和括号（第 74 行）到 tokens。这些标记存储在字符串向量中。例如，如果表达式是 (13 + 2) * 4 - 3，则标记为 {, 13, +, 2, ), *, 4, -, 和 3。

evaluateExpression 函数在 for 循环中扫描每个标记（第 77–122 行）。如果标记是操作数，则将其压入 operandStack（第 120 行）。如果标记是 + 或 – 运算符（第 79 行），则处理 operatorStack 栈顶的所有运算符（如果有）（第 81–87 行），并将新扫描的运算符压入栈中（第 90 行）。如果标记是 * 或 / 运算符（第 92 行），则处理 operatorStack 栈顶的所有 * 和 / 运算符（如果有）（第 95–99 行），并将新扫描的运算符压入栈中（第 102 行）。如果标记是 ( 符号（第 104 行），则将其压入 operatorStack。如果标记是 ) 符号（第 108 行），则处理 operatorStack 栈顶的所有运算符，直到遇到 ) 符号（第 111–114 行），并从栈中弹出 ) 符号（第 116 行）。

在考虑完所有标记后，程序处理 operatorStack 中剩余的运算符（第 125–128 行）。

processAnOperator 函数（第 136–150 行）处理一个运算符。该函数从 operatorStack 中弹出运算符（第 139 行），从 operandStack 中弹出两个操作数（第 140–141 行）。根据运算符，该函数执行操作并将操作结果压回 operandStack（第 143、145、147、149 行）。

- 12.18 跟踪使用清单 12.11 中的程序如何求值表达式 (3 + 4) * (1 – 3) – ((1 + 3) * 5 – 4)。

## 关键术语

| 模板 | 476 | 模板前缀 | 478 |
|---|---|---|---|
| 模板类 | 482 | 类型参数 | 478 |
| 模板函数 | 487 | | |

## 章节摘要

- 1. 模板提供在函数和类中参数化类型的能力。
- 2. 你可以定义使用泛型类型的函数或类，这些泛型类型可以由编译器替换为具体类型。
- 3. 函数模板的定义以关键字 template 开头，后跟参数列表。每个参数必须由可互换的关键字 class 或 typename 前导，形式为
  <typename typeParameter> 或
  <class typeParameter>
- 4. 定义泛型函数时，最好先从非泛型函数开始，调试和测试它，然后再将其转换为泛型函数。
- 5. 类模板的语法基本上与函数模板相同。你将模板前缀放在类定义之前，就像将模板前缀放在函数模板之前一样。
- 6. 如果需要以先进后出的方式处理元素，请使用栈来存储元素。
- 7. 数组创建后大小固定。C++ 提供了 vector 类，它比数组更灵活。
- 8. vector 类是一个泛型类。你可以使用它来创建具体类型的对象。
- 9. 你可以像使用数组一样使用 vector 对象，但如果需要，vector 的大小可以自动增长。

## 测验

在 www.cs.armstrong.edu/liang/cpp3e/quiz.html 在线回答本章的测验。

## 编程练习

### 第 12.2–12.3 节

- 12.1（数组中的最小值）设计一个泛型函数，从数组中返回最小元素。该函数应有两个参数。一个是泛型类型的数组，另一个是数组的大小。使用 int、double 和 string 值的数组测试该函数。

- 12.2（选择排序）重写清单 7.11 SelectionSort.cpp 中的选择排序函数，以使用泛型类型作为数组元素。使用 int、double 和 string 值的数组测试该函数。

- 12.3（冒泡排序）重写编程练习 7.14 中的冒泡排序函数，以使用泛型类型作为数组元素。使用 int、double 和 string 值的数组测试该函数。

- 12.4（是否严格相同？）编写以下函数以检查两个数组是否严格相同。
  
  template <typename T>
  bool areStrictlyIdentical(const T list1[], const T list2[], int size)
  
  使用 int、double 和 string 值的数组测试该函数。

- 12.5（最大值）编写一个泛型函数来查找最大的三个值。你的函数应有三个相同类型的参数。使用 int、double 和 string 值测试该函数。

### 第 12.4–12.5 节

- *12.6（函数 printStack）将 printStack 函数作为实例函数添加到 Stack 类中，以显示栈中的所有元素。Stack 类在清单 12.4 GenericStack.h 中介绍。

- *12.7（函数 position）将 position(T element) 函数作为实例函数添加到 Stack 类中，以查找元素在栈中的位置。Stack 类在清单 12.4 GenericStack.h 中介绍。

### 第 12.6–12.7 节

- **12.8（实现 vector 类）标准 C++ 库中提供了 vector 类。作为练习实现 vector 类。标准 vector 类有许多函数。对于此练习，仅实现 UML 类图中定义的函数，如图 12.2 所示。

- 12.9（使用 vector 实现栈类）在清单 12.4 中，GenericStack 使用数组实现。使用 vector 实现它。

- 12.10（Course 类）重写清单 11.19 CourseWithCustomCopyConstructor.h 中的 Course 类。使用 vector 替换数组来存储学生。

- **12.11（模拟：优惠券收集者问题）使用 vector 表示数组，重写编程练习 7.21。

- **12.12（几何：同一直线？）使用 vector 表示数组，重写编程练习 8.16。

![](img/a3e51f581794c1a71fc8822a36605679_507_0.png)

