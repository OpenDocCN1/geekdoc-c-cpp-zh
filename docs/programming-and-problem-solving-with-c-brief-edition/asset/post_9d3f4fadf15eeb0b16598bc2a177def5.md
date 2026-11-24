

int main()
{
    .
    .
    .
    C();
    B();
    A();
    return 0;
}

void A()
{
    .
    .
    .
}

void B()
{
    .
    .
    .
}

void C()
{
    .
    .
    .
}

![](img/2f70687b46b1c97cd2f65c31b526af4b_385_0.png)

## FIGURE 8.2 Physical Versus Logical Order of Functions

| Main | Level 0 |
| :--- | :--- |
| Print lines (2) | |
| Print "Welcome Home!" | |
| Print lines (4) | |

| Print Lines (in: numLines) | Level 1 |
| :--- | :--- |
| FOR count going from 1 to numLines | |
| Print ******************** | |

Here is a second version of the program, which uses just one function to do the printing. We call it NewWelcome.

```
// *******************************************************
// NewWelcome program
// This program prints a "Welcome Home" message
// *******************************************************
#include <iostream>
using namespace std;

void PrintLines(int numLines); // Function prototype
// This function prints lines of asterisks, where
// numLines specifies how many lines to print

int main()
{
  PrintLines(2);
  cout << " Welcome Home!" << endl;
  PrintLines(4);
  return 0;
}

// *******************************************************

void PrintLines(int numlines)
{
  for (int count = 1; count <= numlines; count++)
    cout << "*****************" << endl;
}
```

In the function heading of PrintLines, you see some code between the parentheses that looks like a variable declaration. This code is a parameter declaration.

As you learned in earlier chapters, the items listed in the call to a function are the arguments. We have been using arguments, which constitute the external view of a function interface, for some time now.

- Argument: A variable or expression listed in a call to a function.
- Parameter: A variable declared in a function heading.

The variables declared in the function heading are parameters. They provide identifiers within the function by which we can refer to the values supplied through the arguments. Parameters are the internal view of the function interface.

In the NewWelcome program, the arguments in the two function calls are the constants 2 and 4, and the parameter in the PrintLines function is named numLines. The main function first calls PrintLines with an argument of 2. When control is turned to PrintLines, the parameter numLines is initialized to 2. Within PrintLines, the count-controlled loop executes twice and the function returns. The second time PrintLines is called, the parameter numLines is initialized to the value of the argument, 4. The loop executes four times, after which the function returns.

Here is another version of the main function, just to show that the arguments can be variables instead of constants:

```
int main()
{
  int LineCount;
  LineCount = 2;
  PrintLines(LineCount);
  cout << " Welcome Home!" << endl;
  LineCount = 4;
  PrintLines(LineCount);
  return 0;
}
```

In this version, each time `main` calls `PrintLines`, a copy of the value in `LineCount` is passed to the function to initialize the parameter `numlines`. As you can see, the argument and the parameter can have different names.

`NewWelcome` illustrates that a function can be called from many places in `main` (or from other functions). If a task must be done in more than one place in a program, we can avoid repetitive coding by writing it as a function and then calling it wherever we need it.

If more than one argument is passed to a function, the arguments and parameters are matched by their relative positions in the two lists. For example, if you want `PrintLines` to print lines consisting of any selected character, not only asterisks, you could rewrite the function so that its heading is

```
void PrintLines(int numlines, char whichChar)
```

A call to this function might look like this:

```
PrintLines(3, '^');
```

The first argument, 3, is matched with `numlines` because `numlines` is the first parameter. Likewise, the second argument, `'^'`, is matched with the second parameter, `whichChar`.

- 8.21 When a function call is encountered where does control pass to? (p. 359)
- 8.22 When a function returns where is control passed to? (p. 359)
- 8.23 What is the difference between a function argument and a function parameter? (p. 361)
- 8.24 If more than one argument is passed to a function in what order are they matched with the parameters? (p. 362)

## 8.3 Syntax and Semantics of Void Functions

### Function Call (Invocation)

As we've seen, to call (or invoke) a void function, we use its name as a statement, with the arguments in parentheses following the name. Here is the syntax template of a function call to a void function:

FunctionCall (to a void function)

```
FunctionName ( ArgumentList );
```

Note that the argument list is optional, but the parentheses are required even if the list is empty.

If the list includes two or more arguments, you must separate them with commas. Here is the syntax template for ArgumentList:

ArgumentList

```
Expression , Expression ...
```

When a function call is executed, the arguments are passed to the parameters according to their positions, left to right, and control is then transferred to the first executable statement in the function body. When the last statement in the function has executed, control returns to the point from which the function was called.

### Function Declarations and Definitions

In C++, a function's declaration must physically precede any function call. The declaration gives the compiler the name of the function, the form of the function's return value (either void or a data type like int or float), and the data types of the parameters.

The NewWelcome program contains three function declarations. The first one (the statement labeled “Function prototype”) does not include the body of the function. The remaining two—for main and PrintLines—include bodies for the functions.

In C++ terminology, a function declaration that omits the body is called a function prototype, and a declaration that does include the body is called a function definition. We can use a Venn diagram to illustrate that all definitions are declarations, but not all declarations are definitions:

Function prototype A function declaration without the body of the function.
Function definition A function declaration that includes the body of the function.

![](img/2f70687b46b1c97cd2f65c31b526af4b_388_0.png)

In general, C++ distinguishes declarations from definitions by whether memory space is allocated for the item. For example, a function prototype is merely a declaration—that is, it specifies only the unique properties of a function. By comparison, a function definition does more: it causes the compiler to allocate memory for the instructions in the body of the function.²

The rule throughout C++ is that you can declare an item as many times as you wish, but you can define it only once. In the NewWelcome program, we could include many function prototypes for PrintLines (though we have no reason to do so), but only one function definition is allowed.

### Function Prototypes

Function prototypes allow us to declare functions before they are defined, so that we can arrange their definitions in any order. As we've noted, C++ programmers typically define main first, followed by all other functions.

Aside from style, there is a situation in C++ where function prototypes are essential. Suppose that two functions, A and B, call each other. If we write the definition of A followed by the definition of B, then within A a call to B generates a message that identifier B is undeclared. Of course, reversing the order of the definitions won't solve the problem. The solution is to write a prototype for B preceding the definition of A, so that B is declared

2. Technically, all of the variable declarations we've used so far have been variable definitions as well as declarations—they allot memory for the variable. In Chapter 9, we see examples of variable declarations that aren't variable definitions.

