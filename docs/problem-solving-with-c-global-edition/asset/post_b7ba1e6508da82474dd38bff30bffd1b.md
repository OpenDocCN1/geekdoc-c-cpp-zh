
A function for obtaining input should set the values of one or more variables to values typed in at the keyboard, so the function call should have one or more variables as arguments and should change the values of these argument variables. With the call-by-value formal parameters that we have used until now, an argument in a function call can be a variable, but the function takes only the value of the variable and does not change the variable in any way. With a call-by-value formal parameter only the value of the argument is substituted for the formal parameter. For an input function, we want the variable (not the value of the variable) to be substituted for the formal parameter. The call-by-reference mechanism works in just this way. With a call-by-reference formal parameter (also called simply a reference parameter), the corresponding argument in a function call must be a variable and this argument variable is substituted for the formal parameter. It is as if the argument variable were literally copied into the body of the function definition in place of the formal parameter. After the argument is substituted in, the code in the function body is executed and this code can change the value of the argument variable.

A call-by-reference parameter must be marked in some way so that the compiler will know it from a call-by-value parameter. The way that you indicate a call-by-reference parameter is to attach the ampersand sign, &, to the end of the type name in the formal parameter list in both the function declaration and the header of the function definition. For example, the following function definition has one formal parameter, f_variable, and that formal parameter is a call-by-reference parameter:

```cpp
void get_input (double& f_variable)
{
    using namespace std;
    cout << "I will convert a Fahrenheit temperature"
         << " to Celsius.\n"
         << "Enter a temperature in Fahrenheit: ";
    cin >> f_variable;
}
```

In a program that contains this function definition, the following function call sets the variable f_temperature equal to a value read from the keyboard:

```
get_input(f_temperature);
```

Using this function definition, we could easily rewrite the program shown in Display 5.2 so that the subtask of reading the input is accomplished by this function call. However, rather than rewrite an old program, let's look at a completely new program.

Display 5.4 demonstrates call-by-reference parameters. The program doesn't do very much. It just reads in two numbers and writes the same numbers out, but in the reverse order. The parameters in the functions get_numbers and swap_values are call-by-reference parameters. The input is performed by the function call

```
get_numbers(first_num, second_num);
```

## DISPLAY 5.4 Call-by-Reference Parameters

```cpp
//Program to demonstrate call-by-reference parameters.
#include <iostream>
void get_numbers(int& input1, int& input2);
//Reads two integers from the keyboard.
void swap_values(int& variable1, int& variable2);
//Interchanges the values of variable1 and variable2.
void show_results(int output1, int output2);
//Shows the values of variable1 and variable2, in that order.
int main( )
{
    int first_num = 0, second_num = 0;

    get_numbers(first_num, second_num);
    swap_values(first_num, second_num);
    show_results(first_num, second_num);

    return 0;
}

//Uses iostream:
void get_numbers (int& input1, int& input2)
{
    using namespace std;
    cout << "Enter two integers: ";
    cin >> input1
        >> input2;
}

void swap_values(int& variable1, int& variable2)
{
    int temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}

//Uses iostream:
void show_results(int output1, int output2)
{
    using namespace std;
    cout << "In reverse order the numbers are: "
        << output1 << " " << output2 << endl;
}
```

### Sample Dialogue

```
Enter two integers: 5 10
In reverse order the numbers are: 10 5
```

The values of the variables first_num and second_num are set by this function call. After that, the following function call reverses the values in the two variables first_num and second_num:

```
swap_values(first_num, second_num);
```

In the next few subsections we describe the call-by-reference mechanism in more detail and also explain the particular functions used in Display 5.4.

## Call-by-Reference in Detail

In most situations, the call-by-reference mechanism works as if the name of the variable given as the function argument were literally substituted for the call-by-reference formal parameter. However, the process is a bit more subtle than that. In some situations, this subtlety is important, so we need to examine more details of this call-by-reference substitution process.

Recall that program variables are implemented as memory locations. The compiler assigns one memory location to each variable. For example, when the program in Display 5.4 is compiled, the variable first_num might be assigned location 1010, and the variable second_num might be assigned 1012. For purposes of this example, consider these variables to be stored at these memory locations. In other words, after executing the line

```
int first_num = 0, second_num = 0;
```

the value 0 will be stored at memory locations 1010 and 1012. The arrows in the diagram below point to the memory locations referenced by the variables.

| Memory Location | Value |
|---|---|
| ... | |
| 1008 | |
| 1010 | 0 |
| 1012 | 0 |
| 1014 | |
| ... | |

Next, consider the following function declaration from Display 5.4:

```
void get_numbers(int& input1, int& input2);
```

The call-by-reference formal parameters input1 and input2 are place holders for the actual arguments used in a function call.

### Call-by-Reference

To make a formal parameter a call-by-reference parameter, append the ampersand sign & to its type name. The corresponding argument in a call to the function should then be a variable, not a constant or other expression. When the function is called, the corresponding variable argument (not its value) will be substituted for the formal parameter. Any change made to the formal parameter in the function body will be made to the argument variable when the function is called. The exact details of the substitution mechanisms are given in the text of this chapter.

### EXAMPLE (OF CALL-BY-REFERENCE PARAMETERS IN A FUNCTION DECLARATION):

```
void get_data(int& first_in, double& second_in);
```

Now consider a function call like the following from the same display:

```
get_numbers(first_num, second_num);
```

When the function call is executed, the function is not given values stored in first_num and second_num. Instead, it is given the memory locations associated with each name. In this example, the locations are

- 1010
- 1012

which are the locations assigned to the argument variables first_num and second_num, in that order. It is these memory locations that are associated with the formal parameters. The first memory location is associated with the first formal parameter, the second memory location is associated with the second formal parameter, and so forth. In our example input1 is the first parameter, so it gets the same memory location as first_num. The second parameter is input2 and it gets the same memory location as second_num. Diagrammatically, the correspondence is

| Memory Location | Value |
|---|---|
| ... | |
| 1008 | |
| 1010 | 0 |
| 1012 | 0 |
| 1014 | |
| ... | |

When the function statements are executed, whatever the function body says to do to a formal parameter is actually done to the variable in the memory location associated with that formal parameter. In this case, the instructions in the body of the function get_numbers say that a value should be stored in the formal parameter input1 using a cin statement, and so that value is stored in the variable in memory location 1010 (which happens to be where the variable first_num is stored). Similarly, the instructions in the body of the function get_numbers say that a value should then be stored in the formal parameter input2 using a cin statement, and so that value is stored in the variable in memory location 1012 (which happens to be where the variable second_num is stored). Thus, whatever the function instructs the computer to do to input1 and input2 is actually done to the variables first_num and second_num. For example, if the user enters 5 and 10 as in Display 5.4, then the result is

| Memory Location | Value |
|---|---|
| ... | |
| 1008 | |
| 1010 | 5 |
| 1012 | 10 |
| 1014 | |
| ... | |

When the function get_numbers exits, the variables input1 and input2 go out of scope and are lost. This means we can no longer retrieve the data values at 1010 and 1012 through the variables input1 and input2. However, the data still exists in memory location 1010 and 1012 and is accessible through the variables first_num and second_num within the scope of the main function. These details of how the call-by-reference mechanism works in this function call to get_numbers are described in Display 5.5.

It may seem that there is an extra level of detail, or at least an extra level of verbiage. If first_num is the variable with memory location 1010, why do we insist on saying “the variable at memory location 1010” instead of simply saying “first_num”? This extra level of detail is needed if the arguments and formal parameters contain some confusing coincidence of names. For example, the function get_numbers has formal parameters named input1 and input2. Suppose you want to change the program in Display 5.4 so that it uses the function get_numbers with arguments that are also named input1 and input2, and suppose that you want to do something less than obvious. Suppose you want the first number typed in to be stored in a variable named input2, and the second
