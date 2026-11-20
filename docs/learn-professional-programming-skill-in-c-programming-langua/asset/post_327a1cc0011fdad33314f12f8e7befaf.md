
```cpp
cout<<"The address of x = "<<&x<<"\n";
cout<<"The address of y = "<<&y<<"\n";
cout<<"The value of y = "<<y;
getch();
return 0;
}
```

Following would be the output of this program:

```
The value of x = 2
The value of x = 2
The address of x = 0x8f83fff4
The address of x = 0x8f83fff4
The address of y = 0x8f83fff2
The value of y = 0x8f83fff4
```

## Pointer-to-Pointer Variables

A pointer variable that stores the memory address of another pointer variable is called pointer-to-Pointer variable. To declare a Pointer-to-Pointer variable, two asterisks * characters are used before its name. The two asterisk * characters indicates a Pointer-to-Pointer variable. There is no limit to declare pointer variables for other pointer variables. For example, we can also declare Pointer-to-Pointer-to-Pointer variables. To declare a Pointer-to-Pointer-to-Pointer variable, three asterisks * characters are used before its name similarly, to declare a Pointer-to-Pointer-to-Pointer-to-Pointer variable, four asterisks * characters are used before its name and so on. Therefore, a pointer variable that is declared with one asterisk character is called pointer variable, a pointer variable that is declared with two asterisk characters is called Pointer-to-Pointer variable, a pointer variable that is declared with three asterisk characters is called Pointer-to-Pointer-to-Pointer variable and a pointer variable that is declared with four asterisk characters is called Pointer-to-Pointer-to-Pointer-to-Pointer variable and so on. The following declaration explains Pointer-to-Pointer variables in details:

```
int *a;           //Pointer variable
int **b;          //Pointer-to-Pointer variable
int ***c;         //Pointer-to-Pointer-to-Pointer variable
int ****d;        //Pointer-to-Pointer-to-Pointer-to-Pointer variable
int *****e;       //Pointer-to-Pointer-to-Pointer-to-Pointer-to-
                  //Pointer variable
```

In the above declaration we declared five integer pointer variables. The first pointer variable is a simple pointer variable that stores the memory address of a non-pointer integer variable while the remaining four pointer variables store the memory addresses of other pointers variables. We can declare pointer-to-pointer variables for each data type. The following program explains pointer-to-pointer variables in details:

## Program # 3

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
    int x = 2;
    int *y;       //declare pointer variable
    int **z;      //declare pointer-to-pointer variable
    y = &x;       //store the address of x into y
    z = &y;       //store the address of y into z
    cout<<"The value of x = "<<x<<"\n";
    cout<<"The value of x = "<<*y<<"\n";
    cout<<"The value of x = "<<**z<<"\n";
    cout<<"The value of x = "<<***(&z)<<"\n";
    cout<<"The address of x = "<<&x<<"\n";
    cout<<"The address of x = "<<y<<"\n";
    cout<<"The address of x = "<<*(&y)<<"\n";
    cout<<"The address of x = "<<**z<<"\n";
    cout<<"The address of x = "<<*z<<"\n";
    cout<<"The value of y = "<<y<<"\n";
    cout<<"The value of y = "<<*z<<"\n";
    cout<<"The address of y = "<<&y<<"\n";
    cout<<"The address of y = "<<z<<"\n";
    cout<<"The address of y = "<<*(&z)<<"\n";
    getch();
    return 0;
}
```

Following would be the output of this program:
The value of x = 2
The value of x = 2
The value of x = 2
The value of x = 2
The value of x = 2
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The address of x = 0x8f8dfff4
The value of y = 0x8f8dfff4
The value of y = 0x8f8dfff4
The address of y = 0x8f8dfff2
The address of y = 0x8f8dfff2
The address of y = 0x8f8dfff2

## Function Pointers

A function pointer is a pointer variable that stores the memory address of a function. Each function has a memory address like variables. When we declare a function then a memory address is assigned to it. If we want to store the memory address of a function in a pointer variable then we declare a function pointer variable because the ordinary pointer variables do not have the ability to store the memory address of a function. A function pointer variable stores the memory address of a function and also invokes or calls that function like a normal function call. A function pointer variable is a pointer variable but its declaration is similar to a function declaration. A function pointer variable has a return type and takes a list of arguments or parameters like a function. The declaration of a function pointer variable is similar to the declaration of a function we want to store its memory address. If we want to declare a function pointer variable for a function then the return type and the parameters list of the function pointer variable must be similar to the return type and the parameters list of the function we want to store its memory address. Following is the general declaration of a function pointer variable:

```
Return_type (*Variable_name) (Parameters_list);
```

The Return_type indicates the return type of a function pointer variable, the Variable_name indicates the name of a function pointer variable we want to declare, and the Parameter_list indicates arguments or parameters list. The arguments or parameters list of a function pointer variable must be similar to the arguments or parameters list of a function for which we want to declare the function pointer variable. The return type of a function pointer variable is also similar to the function return type. For example if the return type of a function is void then the return type of a function pointer variable must be void similarly, if the return type of a function is integer then the return type of the function pointer variable must be integer and so on. To assign the memory address of a function to a function pointer variable, we simply assign the name of the function to a function pointer variable without using the ampersand & operator because like arrays the name of a function is the base address of the function.

## Invoke or call a Function using Function Pointer

When we invoke or call a function using a function pointer variable then we declare a function pointer variable and store the memory address of a function in the function pointer variable and then we invoke or call that function. The return type and the parameters list of the function pointer variable must be the same as the return type and the parameters list of the function we want to invoke or call. To invoke or call a function, the memory address of the function is stored in the function pointer variable and then invokes or calls that function. To assign the memory address of a function into a function pointer variable, the function name is simply assigned to the function pointer variable using the assignment operator. Following is the general syntax to assign the memory address of a function into a function pointer variable:

Function_Pointer_Variable = Function_name

In the above declaration the Function_Pointer_Variable indicates a function pointer variable and the Function_name indicates the name of a function we want to store its memory address in a function pointer variable. When we assigned the memory address of a function into a function pointer variable then the following two syntaxes are used to invoke or call that function by using the function pointer variable:

| Syntax # 1 | Syntax # 2 |
| --- | --- |
| (*Function_Pointer_Variable)(); | Function_Pointer_Variable (); |

The above two syntaxes of function pointer variables are used to invoke or call a function. In the above declarations the Function_Pointer_Variable indicates the name of a function pointer variable, and the last pair of small parentheses () indicates the arguments or parameters list of a function pointer variable. If we want to send values from function calling point to the function body using a function pointer variable then we assign these values to the arguments or parameters of the function pointer variable and if we do not want to send any value to the function then we use a void keyword inside in the parentheses of the function pointer variable. The first syntax of the function pointer variable uses an asterisk operator while the second syntax of function pointer variable does not use the asterisk operator. The above both syntaxes of function pointer variables are used to invoke or call a function.
