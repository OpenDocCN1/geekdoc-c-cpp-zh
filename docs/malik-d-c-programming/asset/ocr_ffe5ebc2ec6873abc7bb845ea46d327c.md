```
```cpp
if (num == 1)
    func1();
else if (num == 2)
    func2();
else
    cout << "Invalid input. You must enter a 1 or 2" << endl;
} return 0;
```
```

```
```cpp
void func1()
{
    cout << "Programming I." <<endl;
}
```
```

```
```cpp
void func2()
{
    cout << "Programming II." << endl;
}
```
```

+   a. What is the output if the input is 1?
+   b. What is the output if the input is 2?
+   c. What is the output if the input is 3?
+   d. What is the output if the input is -1?

23. Write the definition of a void function that takes as input a decimal number and outputs 3 times the value of the decimal number. Format your output to two decimal places. (6, 7, 8)

24. Write the definition of a void function that takes as input two decimal numbers. If the first number is nonzero, it outputs the second number divided by the first number; otherwise, it outputs a message indicating that the second number cannot be divided by the first number because the first number is 0. (6, 7, 8)

25. Write the definition of a void function with three reference parameters of type int, double, and string. The function sets the values of the int and double variables to 0 and the value of the string variable to an empty string. (6, 7, 8)

26. Write the definition of a void function that takes as input three parameters of type int, say sum, prod, and num. The function updates the values of sum by adding the value of num, and the value of prod by multiplying the value of num. The new values of sum and prod are reflected in the calling environment. (6, 7, 8)

27. What is the output of the following program? (6, 7, 8)

```
```cpp
#include <iostream>
using namespace std;

void find(int& a, int b, int& c);
```
```