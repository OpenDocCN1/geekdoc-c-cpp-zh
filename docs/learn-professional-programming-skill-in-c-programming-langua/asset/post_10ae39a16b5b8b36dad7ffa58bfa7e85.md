
code. The function parameters are the way of communication between the function call and the function definition (function body). The parameters are variables enclosed in parenthesis that hold and carry data from calling point of the program to the function body. If a function uses more than one parameter then they are separated from each other by using commas between them. Each parameter sends a single value at a time. If we do not want to send values from calling point of a function to the function body or function definition then we use a keyword void. The void keyword is used as a parameter instead of List_of_Arguments that tells to the compiler that the function does not take any parameter and does not send any value or data.

## Return_type

The Return_type of a function indicates the return value of a function. When we call a function then the program control transfers to the function body and executes that function. When a function is executed successfully then the program control returns back to the calling code of the program. When function returns the program control then it also returns a single value to the calling code of the program. The return value of a function is the calculated value of a function or it is the result of a function. The return value of a function depends on the function type because all functions don't return values. Some functions return values while some other functions don't return any value. A function that does not return any value then the return type of that function is void. A void keyword is used as a return type that indicates that the function does not return any value.

A function can return only a single value at a time. When a function returns a value to the calling code or calling point of the program then we declare a variable and assigned the returned value of the function to that variable. The type of that variable depends on the nature or type of the returned value. If the return value a function is integer then we declare an integer variable, if the returned value of a function is a float value then we declare a float variable, and if the return value of a function is a character value then we declare a character variable and so on.

## Examples of Function Prototype

The following examples demonstrate the working of function prototype in details:

- void message(void);
- int xyz(void);
- int average(int, int, float);

In the above declarations we declared three functions. The names of these functions are “message”, “xyz”, and “average” respectively. The first function “message” has no arguments or parameters and does not return any value. The second function “xyz” has no arguments or parameters but it returns an integer value because its return type is int. The third function “average” has three arguments, the first and the second arguments are integers, and the third argument is a float. It means that the third function takes three values, two values are integers and one value is a float from function call and it produces the integer result because its return type is int.

## Function Call

The function call is the second part of a function that indicates the calling codes or calling point of a program. The calling codes or calling point of a program is a location in a program from where a function is called. A function must be called by its name, followed by an arguments list. The arguments may either be constant values or variables. When a function is called then the control is transferred to the body of function definition and the codes inside the body are executed. When a function is successfully executed then the control is transferred back to the function call and the next statement after the calling point is executed.

## Function Definition

The function definition is the third part of a function that indicates the actual function and it is actually the function body that contains a set of instructions or statements that are executed to perform a specific task. A Function definition has further two parts such as function declarator part and function body. The first part is a function declarator. The declarator of a function is same as function prototype but it does not require a semicolon. The function body is enclosed within curly braces. The area between the two curly braces is called body of the function. The set of instructions or statements are written between these braces. Following is the general syntax of function definition:

```
Return_type Function_name(List_of_Arguments)
{
    -----------------------> Function Body
}
```

### Program # 1

| Write a user-defined function that displays a simple message on the screen. |
|---|
| #include<iostream> |
| #include<conio.h> |
| using namespace std; |
| void message(void); |
| int main() |
| { |
| message(); |
| getch(); |
| return 0; |
| } |
| void message() |
| { |
| cout<<"Welcome to C++"; |
| } |

## Actual and Formal Arguments

The arguments that are declared in the caller function and are transferred to the function call are called actual arguments while the arguments that are declared in the function declarator to hold the values of the actual arguments are called formal arguments. The following program explains the actual and formal arguments or parameters in details:

### Program # 2

```
#include<iostream>
#include<conio.h>
using namespace std;
int addition(int, int);	//Function prototype
int main()
{
int a = 2, b = 3;
cout<<addition(a, b);	// Actual Arguments
getch();
return 0;
}
int addition(int x, int y)	// Formal Arguments
{
return x + y;
}
```

## Rules for declaring User-defined Functions

Following are some fundamental rules that must be considered while declaring the Functions:

- 1) In a program two functions don't have the same identical names.
- 2) In a single program if two functions have the same identical names then their arguments or parameters must be different.
- 3) A function name always starts with an alphabetic letter or with an underscore character and cannot start with any numeric value for example, 2fun, and 34fun etc are not the valid names for function. After the first letter we can use numeric values and additional underscores characters.
- 4) No special symbols other than an underscore can be allowed in a function name.

## The return Statement

The return statement is a keyword that is used to stop execution of the current function and transfer control back to the function call or function calling code. The return statement also sends or returns a single value to the function call or function calling point. When a return statement returns a value to the calling point of the program then we declare a variable in the calling point of the program to take the return value of the return statement. Following is the general syntax of the return statement:

```
return Variable_name; or return (Expression);
```

## Passing Variables to a Function

The function parameters or arguments are used to send values or data from function calling point to the function definition or function body. To send values or data from function calling point to the function definition or function body, variables are declared in the function calling point and then these variables are assigned to the arguments of a function at the function calling point and send to the function definition or the function body. Each argument or parameter of a function can carry a single variable at a time. A single function can take one or more arguments or parameters at the same time. The arguments or parameters of a function can be of the same type or of different types. We can pass variables to a function in two ways either by values or by reference. When we declare a variable then a memory space or a memory location is reserved for that variable and a memory address is assigned to that memory space or that memory location. A variable always store value to its associated memory location. A memory location of a variable can be accessed by the address of that memory location. When we pass the actual variables to a function then it is called passing variables by value and when we pass the memory addresses of variables to a function then it is
