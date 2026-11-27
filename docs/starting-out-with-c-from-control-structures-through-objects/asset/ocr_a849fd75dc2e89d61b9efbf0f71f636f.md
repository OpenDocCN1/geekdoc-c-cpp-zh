The function's name is displayMessage. This name gives an indication of what the function does: It displays a message. You should always give functions names that reflect their purpose. Notice that the function's return type is void. This means the function does not return a value to the part of the program that executed it. Also notice the function has no return statement. It simply displays a message on the screen and exits.

# Calling a Function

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

```
Program Output
Hello from main.
Hello from the function displayMessage.
Back in function main again.
```

The function displayMessage is called by the following statement in line 22:

```
displayMessage();
```