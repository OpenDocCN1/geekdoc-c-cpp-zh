
```
matrix[i] = vector<int>(3);

matrix[0][0] = 1; matrix[0][1] = 2; matrix[0][2] = 3;
matrix[1][0] = 4; matrix[1][1] = 5; matrix[1][2] = 6;
matrix[2][0] = 7; matrix[2][1] = 8; matrix[2][2] = 9;
matrix[3][0] = 10; matrix[3][1] = 11; matrix[3][2] = 12;
```

> > **Note**
> > There is a space separating > and > in the line
> > `vector<vector<int> > matrix(4); // Four rows`
> > Without the space, some old C++ compilers may not compile.

Listing 12.10 revises Listing 8.1, PassTwoDimensionalArray.cpp, using vectors.

## LISTING 12.10 TwoDArrayUsingVector.cpp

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

Sum of all elements is 78

The variable `matrix` is declared as a vector. Each element of the vector `matrix[i]` is another vector. So, `matrix[i][j]` represents the ith row and jth column in a two-dimensional array.

The sum function returns the sum of all elements in the vector. The size of the vector can be obtained from the size() function in the vector class. So, you don't have to specify the vector's size when invoking the sum function. The same function for two-dimensional array requires two parameters as follows:

```
int sum(const int a[][COLUMN_SIZE], int rowSize)
```

Using vectors for representing two-dimensional arrays simplifies coding.

### 12.16 Write the code that represents the following array using a vector:

```
int list[4] = { 1, 2, 3, 4};
```

### 12.17 Write the code that represents the following array using a vector:

```
int matrix[4][4] = {
{1, 2, 3, 4},
{5, 6, 7, 8},
{9, 10, 11, 12},
{13, 14, 15, 16}
};
```

## 12.8 Case Study: Evaluating Expressions

Stacks can be used to evaluate expressions.

Stacks have many applications. This section gives an application of using stacks. You can enter an arithmetic expression from Google to evaluate the expression as shown in Figure 12.3.

![](img/ee1edca5e149dc7b6a059a942086b278_501_0.png)

FIGURE 12.3 You can evaluate an arithmetic expression from Google.

How does Google evaluate an expression? This section presents a program that evaluates a compound expression with multiple operators and parentheses (e.g., (15 + 2) * 34 - 2). For simplicity, assume that the operands are integers and operators are of four types: +, -, *, and /.

The problem can be solved using two stacks, named operandStack and operatorStack, for storing operands and operators, respectively. Operands and operators are pushed into the stacks before they are processed. When an operator is processed, it is popped from operatorStack and applied on the first two operands from operandStack (the two operands are popped from operandStack). The resultant value is pushed back to operandStack. The algorithm takes two phases:

### Phase 1: Scanning expression

The program scans the expression from left to right to extract operands, operators, and the parentheses.

- 1.1 If the extracted item is an operand, push it to operandStack.
- 1.2 If the extracted item is a + or - operator, process all the operators at the top of operatorStack with higher or equal precedence (i.e., +, -, *, /), push the extracted operator to operatorStack.
- 1.3 If the extracted item is a * or / operator, process all the operators at the top of operatorStack with higher or equal precedence (i.e., *, /), push the extracted operator to operatorStack.
- 1.4 If the extracted item is a ( symbol, push it to operatorStack.
- 1.5 If the extracted item is a ) symbol, repeatedly process the operators from the top of operatorStack until seeing the ( symbol on the stack.

### Phase 2: Clearing stack

Repeatedly process the operators from the top of operatorStack until operatorStack is empty.

Table 12.22 shows how the algorithm is applied to evaluate the expression (1 + 2) * 4 - 3.

## TABLE 12.22 Evaluate an Expression

| Expression | Scan | Action | operandStack | operatorStack |
| :--- | :--- | :--- | :--- | :--- |
| (1 + 2) * 4 - 3 | ( | Phase 1.4 | | ( |
| (1 + 2) * 4 - 3 | 1 | Phase 1.1 | 1 | ( |
| (1 + 2) * 4 - 3 | + | Phase 1.2 | 1 | + ( |
| (1 + 2) * 4 - 3 | 2 | Phase 1.1 | 2 1 | + ( |
| (1 + 2) * 4 - 3 | ) | Phase 1.5 | 3 | + ( |
| (1 + 2) * 4 - 3 | * | Phase 1.3 | 3 | * |
| (1 + 2) * 4 - 3 | 4 | Phase 1.1 | 4 3 | * |
| (1 + 2) * 4 - 3 | - | Phase 1.2 | 12 | - |
| (1 + 2) * 4 - 3 | 3 | Phase 1.1 | 3 12 | - |
| (1 + 2) * 4 - 3 | none | Phase 2 | 9 | |

Listing 12.11 gives the program.

## LISTING 12.11 EvaluateExpression.cpp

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
122 }
```
