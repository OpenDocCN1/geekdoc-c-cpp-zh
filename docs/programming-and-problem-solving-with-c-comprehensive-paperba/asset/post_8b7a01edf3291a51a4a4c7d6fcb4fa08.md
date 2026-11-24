
- 3. If the compiler displays a message such as `UNDECLARED IDENTIFIER`, check that the identifier isn't misspelled (and that it is, in fact, declared), that the identifier is declared before it is referenced, and that the scope of the identifier includes the reference to it.

- 4. If you intend to use a local name that is the same as a nonlocal name, be aware that a misspelling in the local declaration will wreak havoc. The C++ compiler won't complain, but will cause every reference to the local name to go to the nonlocal name instead.

- 5. Remember that the same identifier cannot be used in both the parameter list and the outermost local declarations of a function.

- 6. With a value-returning function, be sure the function heading and prototype begin with the correct data type for the function return value.

- 7. With a value-returning function, don't forget to use a statement `return Expression;` to return the function value. Make sure the expression is of the correct type, or implicit type coercion will occur.

- 8. Remember that a call to a value-returning function is part of an expression, whereas a call to a void function is a separate statement. (C++ softens this distinction, however, by letting you call a value-returning function as if it were a void function, ignoring the return value. Be careful here.)

- 9. In general, don't use reference parameters in the parameter list of a value-returning function. A reference parameter must be used, however, when an I/O stream object is passed as a parameter.

- 10. If necessary, use your system's debugger (or use debug output statements) to determine when a function is called and if it is executing correctly. The values of the arguments can be displayed immediately before the call to the function (to show the incoming values) and immediately after the call completes (to show the outgoing values). You also may want to display the values of local variables in the function itself to indicate what happens each time it is called.

## Summary

The scope of an identifier refers to the parts of the program in which it is visible. C++ function names have global scope, as do the names of variables and constants that are declared outside all functions and namespaces. Variables and constants declared within a block have local scope; they are not visible outside the block. The parameters of a function have the same scope as local variables declared in the outermost block of the function.

With rare exceptions, it is not considered good practice to declare global variables and reference them directly from within a function. All communication between the modules of a program should be through the argument and parameter lists (and via the function value sent back by a value-returning function). The use of global constants, by contrast, is considered to be an acceptable programming practice because it adds consistency and makes a program easier to change while avoiding the pitfalls of side effects. Well-designed and well-documented functions that are free of side effects can often be reused in other programs. Many programmers, in fact, keep a library of functions that they use repeatedly.

The lifetime of a variable is the period of time during program execution when memory is allocated to it. Global variables have a static lifetime: Memory remains allocated for the duration of the program's execution. By default, local variables have an automatic lifetime: Memory is allocated and deallocated at block entry and block exit. A local variable may be given static lifetime by using the word static in its declaration. This variable has the lifetime of a global variable but the scope of a local variable.

C++ allows a variable to be initialized in its declaration. For a static variable, the initialization occurs only once—when control first reaches its declaration. An automatic variable is initialized each time control reaches the declaration.

C++ provides two kinds of subprograms, void functions and value-returning functions. A value-returning function is called from within an expression and returns a single result that is used in the evaluation of the expression. For the function value to be returned, the last statement executed by the function must be a Return statement containing an expression of the appropriate data type.

All of the scope rules, as well as the rules about reference and value parameters, apply to both void functions and value-returning functions. It is considered poor programming practice, however, to use reference parameters in a value-returning function definition. Doing so increases the potential for unintended side effects. (An exception is when I/O stream objects are passed as parameters. Other exceptions are noted in later chapters.)

We can use stubs and drivers to test functions in isolation from the rest of a program. They are particularly useful in the context of team-programming projects.

## Quick Check Answers

9.1.1 Global. 9.1.2 When a nested block contains a locally declared identifier with the same name. 9.1.3 Class scope, Local scope, Namespace scope, and Global scope. 9.2.1 Variables declared within the functions are local. In Quick1, quest, and qc. In Quick2, quest and forever. 9.2.2 check, quest, and the locally declared qc. 9.2.3 check and qc in the prototype, check and forever in the function definition. The variables q1 and qc are automatic. 9.2.4 During execution of the function definition, 9.2.5 The lifetime of a variable is the period of time in which memory has actually been allocated to it. 9.2.6 A variable whose storage is allocated at block entry and deallocated at block exit. 9.2.7 The duration of the entire program. 9.2.8 An initializer. 9.2.9 Only once. 9.2.10 An automatic variable is initialized each time control enters the block in which it is declared. 9.3.1 The enable part of the initialization of the state of the program through a means other than the well-defined input/output stream list. 9.3.2 Any variable declared outside all functions. 9.3.3 The cin and cout I/O facilities provided by the explicitly defined interface between them. 9.3.4 Reusability. 9.3.4 The cin and cout I/O facilities provided by the standard libraries. 9.3.5 Global constants. 9.4.1 A value-returning function. 9.4.2 Using a type name in place of void, and using a Return statement to pass a value back to the caller. 9.4.3 forever = TempCheck(98.6); 9.4.4 one. 9.4.5 The data type of the value returned by a function. 9.4.6 return; and return Expression; 9.5.1 Loss of precision. 9.5.2 The long integer is truncated, and the leftmost bits in the binary number will be discarded. 9.5.3 unsigned x = -1; 9.5.4 A function's parameters and return values.

## Exam Preparation Exercises

- 1. A function parameter is local to the entire block that is the body of the function. True or false?

- 2. A reference parameter has the same scope as a global variable. True or false?

- 3. A global variable can be referenced anywhere within the program. True or false?

- 4. Function names have global scope. True or false?

- 5. Match the following terms with the definitions given below.
  - a. Scope
  - b. Name precedence
  - c. Scope rules
  - d. Nonlocal identifier
  - e. Lifetime
  - f. Automatic variable
  - g. Static variable
  - h. Side effect
  - i. The semantics that specify where we can reference nonlocal identifiers.
  - ii. A variable for which memory is allocated for the duration of the program.
  - iii. When one function affects another function in a manner that isn't defined by their interface.
  - iv. The precedence that a local identifier has over a global identifier with the same name.
  - v. The region of program code where it is legal to reference an identifier.
  - vi. A variable that has memory allocated at block entry and deallocated at block exit.
  - vii. An identifier declared outside of the current block.
  - viii. The period in which an identifier has memory allocated to it.

- 6. Identify the side effect in the following function.

```
int ExamPrep (int param1, int& param2)
{
    if (param2 = param1)
        return param2;
    else if (param2 > param1)
        return param1;
    else
        return param1 * param2;
}
```

- 7. Identify the side effect in the following program (which uses poor style for naming variables).

```
#include <iostream>
using namespace std;
string a;
int w;
bool GetYesOrNo();
int main ()
{
    cout << "Enter name:";
    cin >> a;
    w = 0;
    cout << " Is there a weight value?";
    if (GetYesOrNo())
    {
        cout << "Enter weight:";
        cin >> w;
    }
    cout << "Name is " << a << " weight is " << w << endl;
}
```
