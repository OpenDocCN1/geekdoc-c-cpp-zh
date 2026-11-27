
The function's name is displayMessage. This name gives an indication of what the function does: It displays a message. You should always give functions names that reflect their purpose. Notice that the function's return type is void. This means the function does not return a value to the part of the program that executed it. Also notice the function has no return statement. It simply displays a message on the screen and exits.

## Calling a Function

A function is executed when it is called. Function main is called automatically when a program starts, but all other functions must be executed by function call statements. When a function is called, the program branches to that function and executes the statements in its body. Let's look at Program 6-1, which contains two functions: main and displayMessage.

```
Program 6-1

1 // This program has two functions: main and displayMessage
2 #include <iostream>
3 using namespace std;
4
5 /**************************************************************
6 // Definition of function displayMessage *
7 // This function displays a greeting. *
8 **************************************************************/
9
10 void displayMessage()
11 {
12 cout << "Hello from the function displayMessage.\n";
13 }
14
15 /**************************************************************
16 // Function main *
17 **************************************************************/
18
19 int main()
20 {
21 cout << "Hello from main.\n";
22 displayMessage();
23 cout << "Back in function main again.\n";
24 return 0;
25 }
```

### Program Output

Hello from main.
Hello from the function displayMessage.
Back in function main again.

The function displayMessage is called by the following statement in line 22:

```
displayMessage();
```

This statement is the function call. It is simply the name of the function followed by a set of parentheses and a semicolon. Let's compare this with the function header:

| Function Header | void displayMessage() |
| Function Call | displayMessage() |

The function header is part of the function definition. It declares the function's return type, name, and parameter list. It is not terminated with a semicolon because the definition of the function's body follows it.

The function call is a statement that executes the function, so it is terminated with a semicolon like all other C++ statements. The return type is not listed in the function call, and, if the program is not passing data into the function, the parentheses are left empty.

> NOTE: Later in this chapter you will see how data can be passed into a function by being listed inside the parentheses.

Even though the program starts executing at main, the function displayMessage is defined first. This is because the compiler must know the function's return type, the number of parameters, and the type of each parameter before the function is called. One way to ensure the compiler will know this information is to place the function definition before all calls to that function. (Later you will see an alternative, preferred method of accomplishing this.)

> NOTE: You should always document your functions by writing comments that describe what they do. These comments should appear just before the function definition.

Notice how Program 6-1 flows. It starts, of course, in function main. When the call to displayMessage is encountered, the program branches to that function and performs its statements. Once displayMessage has finished executing, the program branches back to function main and resumes with the line that follows the function call. This is illustrated in Figure 6-3.

## Figure 6-3

```
void displayMessage()
{
    cout << "Hello from the function displayMessage.\n";
}

int main()
{
    cout << "Hello from main.\n";
    displayMessage();
    cout << "Back in function main again.\n";
    return 0;
}
```

Function call statements may be used in control structures like loops, if statements, and switch statements. Program 6-2 places the displayMessage function call inside a loop.

## Program 6-2

```
// The function displayMessage is repeatedly called from a loop.
#include <iostream>
using namespace std;
//**************************************************
// Definition of function displayMessage *
// This function displays a greeting. *
//**************************************************
void displayMessage()
{
    cout << "Hello from the function displayMessage.\n";
}
//**************************************************
// Function main *
//**************************************************
int main()
{
    cout << "Hello from main.\n";
    for (int count = 0; count < 5; count++)
        displayMessage(); // Call displayMessage
    cout << "Back in function main again.\n";
    return 0;
}
```

### Program Output

Hello from main.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Hello from the function displayMessage.
Back in function main again.

It is possible to have many functions and function calls in a program. Program 6-3 has three functions: main, first, and second.

## Program 6-3

```
// This program has three functions: main, first, and second.
#include <iostream>
using namespace std.
5 /**********************************************************************
6 // Definition of function first *
7 // This function displays a message. *
8 /**********************************************************************
9
10 void first()
11 {
12 cout << "I am now inside the function first.\n";
13 }
14
15 /**********************************************************************
16 // Definition of function second
17 // This function displays a message. *
18 /**********************************************************************
19
20 void second()
21 {
22 cout << "I am now inside the function second.\n";
23 }
24
25 /**********************************************************************
26 // Function main *
27 /**********************************************************************
28
29 int main()
30 {
31 cout << "I am starting in function main.\n";
32 first(); // Call function first
33 second(); // Call function second
34 cout << "Back in function main again.\n";
35 return 0;
36 }
```

### Program Output

I am starting in function main.
I am now inside the function first.
I am now inside the function second.
Back in function main again.

In lines 32 and 33 of Program 6-3, function main contains a call to first and a call to second:

```
first();
second();
```

Each call statement causes the program to branch to a function and then back to main when the function is finished. Figure 6-4 illustrates the paths taken by the program.

## Figure 6-4

![](img/cb50af9c16179642c9b2f83307a76847_335_0.png)

Functions may also be called in a hierarchical, or layered fashion. This is demonstrated by Program 6-4, which has three functions: main, deep, and deeper.

## Program 6-4

```
// This program has three functions: main, deep, and deeper
#include <iostream>
using namespace std.

//************************************************************
// Definition of function deeper *
// This function displays a message. *
//************************************************************

void deeper()
{
cout << "I am now inside the function deeper.\n";
}

//************************************************************
// Definition of function deep *
// This function displays a message. *
//************************************************************

20 void deep()
21 {
22     cout << "I am now inside the function deep.\n";
23     deeper(); // Call function deeper
24     cout << "Now I am back in deep.\n";
25 }
26
27 //**********************************************************
28 // Function main *
29 //**********************************************************
30
31 int main()
32 {
33     cout << "I am starting in function main.\n";
34     deep(); // Call function deep
35     cout << "Back in function main again.\n";
36     return 0;
37 }
```

### Program Output

I am starting in function main.
I am now inside the function deep.
I am now inside the function deeper.
Now I am back in deep.
Back in function main again.

In Program 6-4, function main only calls the function deep. In turn, deep calls deeper. The paths taken by the program are shown in Figure 6-5.

## Figure 6-5

![](img/cb50af9c16179642c9b2f83307a76847_336_0.png)
