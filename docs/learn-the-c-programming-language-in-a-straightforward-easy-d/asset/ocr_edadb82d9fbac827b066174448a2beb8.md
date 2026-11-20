int parameters by value. The function multiplies those two parameters and returns a result to itself. Invoke the function in main and assign a result of the function to a local int variable. Print the result in the console.

```
#include <iostream>
int multiplication(int x, int y)
{
    return x * y;
}
int main()
{
    int myresult = multiplication(10, 20);
    std::cout << "The result is: " << myresult;
}
```

# 20.4 Passing Arguments

Write a program which has a function of type void called custommessage. The function accepts one parameter by reference to const of type std::string and outputs a custom message on the standard output using that parameter's value. Invoke the function in main with a local string.

```
#include <iostream>
#include <string>
void custommessage(const std::string& message)
{
    std::cout << "The string argument you used is: " << message;
}
int main()
{
    std::string mymessage = "My Custom Message.";
```