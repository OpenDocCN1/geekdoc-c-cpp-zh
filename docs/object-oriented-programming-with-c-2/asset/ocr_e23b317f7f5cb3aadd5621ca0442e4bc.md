```
Input-Output:
First-Run:
Enter a value for x
1
Exception caught = a
Second Run:
Enter a value for x
2
Exception caught = 2
```

# Explanation

In Program 20.4, depending on the value of x, an exception is thrown by the program segment embodying the try block and the exception is received by the appropriate catch block and handled. If the value of x is 1, the catch block that receives a character is executed; if the value of x is 2, the catch block that receives an integer is executed and so on.

# 20.5 Catching All the Exceptions in a Single Catch Block

In many real-world programming situations, we may not be able to predict all the possible types of exceptions and as a consequence, we will not be able to design independent catch blocks to handle all the unforeseen exceptions. Fortunately, C++ provides a mechanism of handling this situation, wherein a single catch block would suffice to catch all the exceptions. The syntax of the catch block is as follows:

```
catch (...)
{
    statements
}
```

Note the presence of three dots within the parentheses of the catch block.

# Program 20.5 To Illustrate Catching All the Exceptions in a Single Catch Block

```
#include <iostream.h>
int main(void)
{
    int x;
    cout << "Enter a value for x \n";
    cin >> x;
    try
    {
        switch (x)
        {
            case 1:
            throw 'a';
            break;
        }
```