

必须是一个运算符：它被转换为字符串并压入栈中。如果遇到运算符，则弹出栈顶的两个字符串，将运算符放在它们之间，并将结果字符串重新压入栈中。最终结果从栈中弹出。即使中缀表达式会导致将字符串压入栈中的以下序列，此方案也有效：

这些思想在接下来的程序 16-10 中被使用。

## 程序 16-10

```cpp
// This program converts postfix expressions to infix.
#include <iostream>
#include <cstring>
#include <cctype>
#include <cstdlib>
using namespace std;

string postfixToInfix(istream& inputStream)
{
    int main();
    {
    string input;
    cout << "Enter a postfix expression to convert to infix."
         << "\n(Enter a blank line to quit the program): ";
    getline(cin, input);
    while (input.size() > 0)
    {
    // Convert string to a string stream
    istringstream inputStr(input);
    cout << "Infix expression: ";
    cout << postfixToInfix(inputStr) << endl;
    cout << "\nEnter a postfix expression to evaluate: ";
    getline(cin, input);
    }
    return 0;
    }
}
```

```cpp
20 // Takes as inputstream that contains a single postfix expression p *
21 // and returns a string representing the infix equivalent of p *
22 */
23 string postfixToInfix(istream& in)
24 {
25 // holds intermediate values in computation
26 stack<string> infixStack;
27 // used to read characters in the expression
28 char ch;
29 // Need to read number in the expression
30 string num;
31 // used to remove infix expressions from the stack
32 string lhsExpr, rhsExpr;
33
34 ch = in.peek();
35 while (ch != EOF)
36 {
37 // if we have a whitespace character skip it and
38 // go on with the next iteration of this loop
39 if (isspace(ch))
40 {
41 in.get(ch);
42 ch = in.peek();
43 continue; // do back to top of loop
44 }
45
46 // Whitespace character is next in input stream
47 // if the next character is a number, read it, convert
48 // to a string and push the string onto the infix stack
49 if (isdigit(ch))
50 {
51 in >> num;
52 }
53 // Whitespace character is next in input stream
54 // if the next character is a number, read it, convert
55 // to a string and push the string onto the infix stack
56 if (isdigit(ch))
57 {
58 // if the next character is a number, read it, convert
59 // to a string and push the string onto the infix stack
60 in >> number;
```

```cpp
// Use to convert number to string
// Convert number to string using stringstream
// Push the character onto the stack
// Push the string representing the expression onto the stack
infixstack.push(numberToString(e))
infixstack.push(e)
}
// If the next character is an operator,
// pop the two top infix expressions stored on the
// stack and push the result on the stack
// and then push the result on the stack
infix = infixstack.top()
infixstack.pop()
infix = infixstack.top()
infixstack.pop()
if (e == '+' || e == '-' || e == '*' || e == '/')
infixstack.push("(" + infix + " " + e + " " + ch + ")")
else
cout << "Error in the input expression." << endl;
}
else
cin >> ch; // Otherwise read the operator character
ch = in.peek(); // Prepare for the next iteration of the loop
}
return infixstack.top();
}
```

**带有粗体示例输入的程序输出**
Enter a postfix expression to convert to infix.
The infix equivalent is: 56
Enter a postfix expression to evaluate: 56 2 +
Enter a postfix expression to evaluate: 56 2 + 12 9 - 9 *
The infix equivalent is: ((56 + 2) * (12 - 9)) * 9
Enter a postfix expression to evaluate: [Enter]

## 复习问题与练习

### 简答题

- 1. LIFO 是什么意思？
- 2. pop 操作从栈中取出哪个元素？
- 3. 静态栈和动态栈有什么区别？
- 4. 描述所有栈都执行的两个操作。
- 5. STL 栈被视为容器适配器。这是什么意思？
- 6. STL 栈可以基于哪些类型？默认情况下，STL 栈基于哪种类型？
- 7. FIFO 是什么意思？
- 8. 当元素被添加到队列时，它被添加到哪里？
- 9. 当元素从队列中移除时，它从哪里移除？
- 10. 描述所有队列都支持的两个操作。
- 11. STL 提供哪两个类似队列的容器？
- 12. 假设对空栈执行以下操作：

```
push(8);
push(3);
pop();
push(1);
push(11);
```

在以下图表中插入数字，以显示操作执行后静态栈中将存储的内容。

![](img/c9f24889fd2f47832bbfd58a740f2229_1680_0.png)

- 13. 假设对空栈执行以下操作：

```
push(8);
push(3);
pop();
push(1);
push(13);
pop();
push(7);
```

在以下图表中插入数字，以显示操作执行后静态栈中将存储的内容。

![](img/c9f24889fd2f47832bbfd58a740f2229_1681_0.png)

- 14. 假设对空队列执行以下操作：

  - enqueue(10)
  - enqueue(7)
  - dequeue()
  - enqueue(21)
  - dequeue()

在以下图表中插入数字，以显示操作执行后静态队列中将存储的内容。

![](img/c9f24889fd2f47832bbfd58a740f2229_1681_1.png)

- 15. 假设对空队列执行以下操作：

  - enqueue(10)
  - enqueue(7)
  - dequeue()
  - enqueue(21)
  - dequeue()
  - enqueue(12)
  - dequeue()
  - enqueue(15)

在以下图表中插入数字，以显示操作执行后静态队列中将存储的内容。

![](img/c9f24889fd2f47832bbfd58a740f2229_1681_2.png)

- 16. 对静态队列使用循环数组可以克服什么问题？

## 算法工作台

- 17. 给出使用两个栈实现队列的伪代码。队列操作 enqueue、dequeue 和 empty 必须使用 push、pop 和栈操作来实现。

解释栈的一个常见现实例子是食堂里的盘子堆。找出至少两个其他栈的现实例子。解释如何以后进先出顺序从容器中移除项目，并使用这些例子来解释栈的概念。

## 编程挑战

### 1. 静态栈模板

![](img/c9f24889fd2f47832bbfd58a740f2229_1682_0.png)

在本章中，你学习了 IntStack，一个实现整数静态栈的类。编写一个模板，用于创建任何数据类型的静态栈。使用驱动程序演示该类。

### 2. 动态栈模板

在本章中，你学习了 DynIntStack，一个实现整数动态栈的类。编写一个模板，用于创建任何数据类型的动态栈。使用驱动程序演示该类。

### 3. 静态队列模板

在本章中，你学习了 IntQueue，一个实现整数静态队列的类。编写一个模板，用于创建任何数据类型的静态队列。使用驱动程序演示该类。

### 4. 动态队列模板

在本章中，你学习了 DynIntQueue，一个实现整数动态队列的类。编写一个模板，用于创建任何数据类型的动态队列。使用驱动程序演示该类。

### 5. 错误测试

本章中展示的 DynIntStack 和 DynIntQueue 类分别是使用动态栈和动态队列的抽象数据类型。这些类当前不测试内存分配错误。修改这些类使其能够进行测试。如果可能发生错误，请以适当的方式处理错误条件。（你需要捕获预定义的异常 bad_alloc。）

![](img/c9f24889fd2f47832bbfd58a740f2229_1683_0.png)

注意：如果你已经完成了编程挑战 2 和 4，请修改你创建的模板。

- 6. 动态字符串队列 设计一个在动态队列上存储字符串的类。字符串长度不应固定。使用驱动程序演示该类。

- 7. 队列异常 按以下方式修改程序 16-5 中使用的静态队列类：创建以下异常：QueueOverflow 异常和 QueueUnderflow 异常。修改 enqueue，使其在队列空间不足时抛出此异常。修改 dequeue，使其在队列为空时抛出此异常。修改 dequeueFront，使其在队列为空时抛出此异常。4. 重写主程序，以捕获发生时抛出的异常。队列溢出的异常处理程序应打印适当的错误消息，然后终止程序。

- 8. 计算后缀表达式 编写一个程序，读取后缀表达式并打印它们的值。每个中缀表达式应在单独一行上输入，程序应继续运行，直到用户输入空行。

假设只有二元运算符，且表达式中不包含变量。请注意，你需要使用括号来指示

