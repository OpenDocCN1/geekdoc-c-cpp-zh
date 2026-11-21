# DISPLAY 5.1 Syntax for a void Function Definition

```
void Function Declaration

void Function_Name(Parameter_List);
Function_Declaration_Comment

void Function Definition

void Function_Name(Parameter_List)
{
    Declaration_1
    Declaration_2
    Declaration_Last
    Executable_Statement_1
    Executable_Statement_2
    ...
    Executable_Statement_Last
}
```

# Functions with no arguments

It is perfectly legal, and sometimes useful, to have a function with no arguments. In that case, there simply are no formal parameters listed in the function declaration and no arguments are used when the function is called. For example, the void function initialize_screen, defined next, simply sends a new line command to the screen:

```
void initialize_screen()
{
    using namespace std;
    cout << endl;
    return;
}
```

If your program includes the following call to this function as its first executable statement, then the output from the previously run program will be separated from the output for your program:

```
initialize_screen();
```

Be sure to notice that even when there are no parameters to a function, you still must include the parentheses in the function declaration and in a call to the function. The next programming example shows these two sample void functions in a complete program.