```
VariableType VariableName = InitialValue;
```

The VariableType attribute tells the compiler the nature of data the variable can store, and the compiler reserves the necessary space for it. The name chosen by the programmer is a friendly replacement for the address in the memory where the variable's value is stored.

> **Tip**
> 
> Variable initialization is optional, but it's a good programming practice.

Listing 3.1 shows how variables are declared, initialized, and used in a program that multiplies two numbers supplied by the user.

# Input

# Listing 3.1 Using Variables to Store Numbers and the Result of Their Multiplication

```
1: #include <iostream>
2: using namespace std;
3:
4: int main ()
5: {
6:   cout << "This program multiplies two numbers" << endl;
7:
8:   cout << "Enter the first number: ";
9:   int firstNumber = 0;
10:  cin >> firstNumber;
11:
12:  cout << "Enter the second number: ";
13:  int secondNumber = 0;
14:  cin >> secondNumber;
15:
16:  // Multiply two numbers, store result in a variable
17:  int multiplicationResult = firstNumber * secondNumber;
18:
19:  // Display result
20:  cout << firstNumber << " * " << secondNumber;
21:  cout << " = " << multiplicationResult << endl;
22:
23:  return 0;
24: }
```

# Output

This program multiplies two numbers