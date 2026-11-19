
Listing 12.11 gives the program.

## LISTING 12.11 EvaluateExpression.cpp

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

store last number

operandStack

operatorStack

split expression

scan each token

+ or - scanned

* or / scanned

( scanned

) scanned

![](img/a3e51f581794c1a71fc8822a36605679_505_0.png)

![](img/a3e51f581794c1a71fc8822a36605679_505_1.png)

The program reads an expression as a string (line 23) and invokes the evaluateExpression function (line 26) to evaluate the expression.

The evaluateExpression function creates two stacks operandStack and operatorStack (lines 68, 71) and invokes the split function to extract numbers, operators, and parentheses at the expression (line 74) into tokens. The tokens are stored in a vector of strings. For example, if the expression is (13 + 2) * 4 - 3, the tokens are {, 13, +, 2, ), *, 4, -, and 3.

The evaluateExpression function scans each token in the for loop (lines 77–122). If a token is an operand, push it to operandStack (line 120). If a token is a + or – operator (line 79), process all the operators from the top of operatorStack if any (lines 81–87) and push the newly scanned operator to the stack (line 90). If a token is a * or / operator (line 92), process all the * and / operators from the top of operatorStack if any (lines 95–99) and push the newly scanned operator to the stack (line 102). If a token is a ( symbol (line 104), push it to operatorStack. If a token is a ) symbol (line 108), process all the operators from the top of operatorStack until seeing the ) symbol (lines 111–114) and pop the ) symbol from the stack (line 116).

After all tokens are considered, the program processes the remaining operators in operatorStack (lines 125–128).

The processAnOperator function (lines 136–150) processes an operator. The function pops the operator from operatorStack (line 139) and pops two operands from operandStack (lines 140–141). Depending on the operator, the function performs an operation and pushes the result of the operation back to operandStack (lines 143, 145, 147, 149).

- 12.18 Trace how the expression (3 + 4) * (1 – 3) – ((1 + 3) * 5 – 4) is evaluated using the program in Listing 12.11.

## Key Terms

| template | 476 | template prefix | 478 |
|---|---|---|---|
| template class | 482 | type parameter | 478 |
| template function | 487 | | |

## Chapter Summary

- 1. Templates provide the capability to parameterize types in functions and classes.
- 2. You can define functions or classes with generic types that can be substituted for concrete types by the compiler.
- 3. The definition for the function template begins with the keyword template followed by a list of parameters. Each parameter must be preceded by the interchangeable keywords class or typename in the form
  <typename typeParameter> or
  <class typeParameter>
- 4. When you define a generic function, it is better to start with a nongeneric function, debug and test it, and then convert it to a generic function.
- 5. The syntax for class templates is basically the same as that for function templates. You place the template prefix before the class definition, just as you place the template prefix before the function template.
- 6. If the elements need to be processed in a last-in first-out fashion, use a stack to store the elements.
- 7. The array size is fixed after it is created. C++ provides the vector class, which is more flexible than arrays.
- 8. The vector class is a generic class. You can use it to create objects for concrete types.
- 9. You can use a vector object just like an array, but a vector’s size can grow automatically if needed.

## Quiz

Answer the quiz for this chapter online at www.cs.armstrong.edu/liang/cpp3e/quiz.html.

## PROGRAMMING EXERCISES

### Sections 12.2–12.3

- 12.1 (Minimum in array) Design a generic function that returns a minimum element from an array. The function should have two parameters. One is the array of a generic type, and the other is the size of the array. Test the function with an array of int, double, and string values.

- 12.2 (Selection Sort) Rewrite the selection sort function in Listing 7.11, SelectionSort.cpp, to use a generic type for array elements. Test the function with an array of int, double, and string values.

- 12.3 (Bubble Sort) Rewrite the bubble sort function in Programming Exercise 7.14, to use a generic type for array elements. Test the function with an array of int, double, and string values.

- 12.4 (Are strictly identical?) Write the following function to check if the two arrays are strictly identical.
  
  template <typename T>
  bool areStrictlyIdentical(const T list1[], const T list2[], int size)
  
  Test the function with an array of int, double, and string values.

- 12.5 (Largest values) Write a generic function that finds the largest three values. Your function should have three parameters of the same type. Test the function with int, double, and string values.

### Sections 12.4–12.5

- *12.6 (Function printStack) Add the printStack function into the Stack class as an instance function to display all the elements in the stack. The Stack class was introduced in Listing 12.4, GenericStack.h.

- *12.7 (Function position) Add the position(T element) function into the Stack class as an instance function to find the position of the element in the stack. The Stack class was introduced in Listing 12.4, GenericStack.h.

### Sections 12.6–12.7

- **12.8 (Implement vector class) The vector class is provided in the standard C++ library. Implement the vector class as an exercise. The standard vector class has many functions. For this exercise, implement only the functions defined in the UML class diagram, as shown in Figure 12.2.

- 12.9 (Implement a stack class using a vector) In Listing 12.4, GenericStack is implemented using arrays. Implement it using a vector.

- 12.10 (The Course class) Rewrite the Course class in Listing 11.19, CourseWithCustomCopyConstructor.h. Use a vector to replace an array to store students.

- **12.11 (Simulation: coupon collector’s problem) Rewrite Programming Exercise 7.21 using vectors to represent arrays.

- **12.12 (Geometry: same line?) Rewrite Programming Exercise 8.16 using vectors to represent arrays.

![](img/a3e51f581794c1a71fc8822a36605679_507_0.png)
