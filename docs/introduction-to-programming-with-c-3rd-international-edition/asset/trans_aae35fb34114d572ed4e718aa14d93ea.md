

```
matrix[i] = vector<int>(3);

matrix[0][0] = 1; matrix[0][1] = 2; matrix[0][2] = 3;
matrix[1][0] = 4; matrix[1][1] = 5; matrix[1][2] = 6;
matrix[2][0] = 7; matrix[2][1] = 8; matrix[2][2] = 9;
matrix[3][0] = 10; matrix[3][1] = 11; matrix[3][2] = 12;
```

> > **注意**
> > 行中 > 和 > 之间有一个空格
> > `vector<vector<int> > matrix(4); // Four rows`
> > 如果没有空格，一些旧的 C++ 编译器可能无法编译。

清单 12.10 使用向量修订了清单 8.1，PassTwoDimensionalArray.cpp。

## 清单 12.10 TwoDArrayUsingVector.cpp

```
1 #include <iostream>
2 #include <vector>
3 using namespace std;
4 
5 int sum(const vector<vector<int>>& matrix)
6 {
7     int total = 0;
8 
9     for (unsigned row = 0; row < matrix.size(); row++)
10    {
11        for (unsigned column = 0; column < matrix[row].size(); column++)
12        {
13            total += matrix[row][column];
14        }
15    }
16 
17    return total;
18 }
19 
20 int main()
21 {
22    vector<vector<int>> matrix(4); // Four rows
23 
24    for (unsigned i = 0; i < 4; i++)
25        matrix[i] = vector<int>(3); // Each row has three columns
26 
27    matrix[0][0] = 1; matrix[0][1] = 2; matrix[0][2] = 3;
28    matrix[1][0] = 4; matrix[1][1] = 5; matrix[1][2] = 6;
29    matrix[2][0] = 7; matrix[2][1] = 8; matrix[2][2] = 9;
30    matrix[3][0] = 10; matrix[3][1] = 11; matrix[3][2] = 12;
31 
32    cout << "Sum of all elements is " << sum(matrix) << endl;
33 
34    return 0;
35 }
```

所有元素的和是 78

变量 `matrix` 被声明为一个向量。向量 `matrix[i]` 的每个元素都是另一个向量。因此，`matrix[i][j]` 表示二维数组中的第 i 行和第 j 列。

sum 函数返回向量中所有元素的和。向量的大小可以从向量类的 size() 函数中获得。因此，在调用 sum 函数时，您不必指定向量的大小。用于二维数组的相同函数需要两个参数，如下所示：

```
int sum(const int a[][COLUMN_SIZE], int rowSize)
```

使用向量表示二维数组简化了编码。

### 12.16 编写使用向量表示以下数组的代码：

```
int list[4] = { 1, 2, 3, 4};
```

### 12.17 编写使用向量表示以下数组的代码：

```
int matrix[4][4] = {
{1, 2, 3, 4},
{5, 6, 7, 8},
{9, 10, 11, 12},
{13, 14, 15, 16}
};
```

## 12.8 案例研究：求值表达式

栈可用于求值表达式。

栈有许多应用。本节介绍了使用栈的一个应用。您可以从 Google 输入算术表达式来求值，如图 12.3 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_501_0.png)

图 12.3 您可以从 Google 求值算术表达式。

Google 如何求值表达式？本节介绍了一个程序，用于求值带有多个运算符和括号的复合表达式（例如，(15 + 2) * 34 - 2）。为简单起见，假设操作数是整数，运算符有四种类型：+、-、* 和 /。

该问题可以使用两个栈来解决，分别名为 operandStack 和 operatorStack，用于存储操作数和运算符。在处理之前，操作数和运算符被压入栈中。处理运算符时，它从 operatorStack 中弹出，并应用于 operandStack 中的前两个操作数（这两个操作数从 operandStack 中弹出）。结果值被压回 operandStack。该算法分为两个阶段：

### 阶段 1：扫描表达式

程序从左到右扫描表达式，以提取操作数、运算符和括号。

- 1.1 如果提取的项是操作数，将其压入 operandStack。
- 1.2 如果提取的项是 + 或 - 运算符，处理 operatorStack 栈顶优先级较高或相等的所有运算符（即 +、-、*、/），将提取的运算符压入 operatorStack。
- 1.3 如果提取的项是 * 或 / 运算符，处理 operatorStack 栈顶优先级较高或相等的所有运算符（即 *、/），将提取的运算符压入 operatorStack。
- 1.4 如果提取的项是 ( 符号，将其压入 operatorStack。
- 1.5 如果提取的项是 ) 符号，反复处理 operatorStack 栈顶的运算符，直到在栈上看到 ( 符号。

### 阶段 2：清空栈

反复处理 operatorStack 栈顶的运算符，直到 operatorStack 为空。

表 12.22 显示了如何应用该算法来求值表达式 (1 + 2) * 4 - 3。

## 表 12.22 求值表达式

| 表达式 | 扫描 | 操作 | operandStack | operatorStack |
| :--- | :--- | :--- | :--- | :--- |
| (1 + 2) * 4 - 3 | ( | 阶段 1.4 | | ( |
| (1 + 2) * 4 - 3 | 1 | 阶段 1.1 | 1 | ( |
| (1 + 2) * 4 - 3 | + | 阶段 1.2 | 1 | + ( |
| (1 + 2) * 4 - 3 | 2 | 阶段 1.1 | 2 1 | + ( |
| (1 + 2) * 4 - 3 | ) | 阶段 1.5 | 3 | + ( |
| (1 + 2) * 4 - 3 | * | 阶段 1.3 | 3 | * |
| (1 + 2) * 4 - 3 | 4 | 阶段 1.1 | 4 3 | * |
| (1 + 2) * 4 - 3 | - | 阶段 1.2 | 12 | - |
| (1 + 2) * 4 - 3 | 3 | 阶段 1.1 | 3 12 | - |
| (1 + 2) * 4 - 3 | 无 | 阶段 2 | 9 | |

清单 12.11 给出了该程序。

## 清单 12.11 EvaluateExpression.cpp

```
1 #include <iostream>
2 #include <vector>
3 #include <string>
4 #include <cctype>
5 #include "ImprovedStack.h"
6
7 using namespace std;
8
9 // Split an expression into numbers, operators, and parentheses
10 vector<string> split(const string& expression);
11
12 // Evaluate an expression and return the result
13 int evaluateExpression(const string& expression);
14
15 // Perform an operation
16 void processAnOperator(
17 Stack<int>& operandStack, Stack<char>& operatorStack);
18
19 int main()
20 {
21 string expression;
22 cout << "Enter an expression: ";
23 getline(cin, expression);
24
25 cout << expression << " = "
26 << evaluateExpression(expression) << endl;
27
28 return 0;
29 }
30
31 vector<string> split(const string& expression)
32 {
33 vector<string> v; // A vector to store split items as strings
34 string numberString; // A numeric string
35
36 for (unsigned i = 0; i < expression.length(); i++)
37 {
38 if (isdigit(expression[i]))
39 numberString.append(1, expression[i]); // Append a digit
40 else
41 {
42 if (numberString.size() > 0)
43 {
44 v.push_back(numberString); // Store the numeric string
45 numberString.erase(); // Empty the numeric string
46 }
47
48 if (isspace(expression[i]))
49 {
50 string s;
51 s.append(1, expression[i]);
52 v.push_back(s); // Store an operator and parenthesis
53 }
54 }
55 }
56 // Store the last numeric string
57 if (numberString.size() > 0)
58 v.push_back(numberString);
59
60 return v;
61 }
62
63 // Evaluate an expression
64 int evaluateExpression(const string& expression)
65 {
66 // Create operandStack to store operands
67 Stack<int> operandStack;
68
69 // Create operatorStack to store operators
70 Stack<char> operatorStack;
71
72 // Extract operands and operators
73 vector<string> tokens = split(expression);
74
75 // Phase 1: Scan tokens
76 for (unsigned i = 0; i < tokens.size(); i++)
77 {
78 if (tokens[i][0] == '+' || tokens[i][0] == '-')
79 {
80 // Process all +, -, *, / in the top of the operator stack
81 while (!operatorStack.empty() && (operatorStack.peek() == '+' ||
82 operatorStack.peek() == '-' || operatorStack.peek() == '*' ||
83 operatorStack.peek() == '/'))
84 {
85 processAnOperator(operandStack, operatorStack);
86 }
87
88 // Push the + or - operator into the operator stack
89 operatorStack.push(tokens[i][0]);
90 }
91
92 // * or / scanned
93 else if (tokens[i][0] == '*' || tokens[i][0] == '/')
94 {
95 // Process all *, / in the top of the operator stack
96 while (!operatorStack.empty() && (operatorStack.peek() == '*' ||
97 operatorStack.peek() == '/'))
98 {
99 processAnOperator(operandStack, operatorStack);
100 }
101
102 // Push the * or / operator into the operator stack
103 operatorStack.push(tokens[i][0]);
104 }
105
106 // ( scanned
107 else if (tokens[i][0] == '(')
108 {
109 operatorStack.push('('); // Push '(' to stack
110 }
111
112 // ) scanned
113 else if (tokens[i][0] == ')')
114 {
115 // Process all the operators in the stack until seeing '('
116 while (!operatorStack.empty() && operatorStack.peek() != '(')
117 {
118 processAnOperator(operandStack, operatorStack);
119 }
120 }
121 }
```

