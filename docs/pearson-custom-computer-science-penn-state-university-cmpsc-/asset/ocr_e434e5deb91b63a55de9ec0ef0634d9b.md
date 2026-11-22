# Figure 4

![](bbox=[0.275, 0.135, 0.795, 0.43])

Functions may also be called in a hierarchical, or layered, fashion. This is demonstrated by Program 4, which has three functions: main, deep, and deeper.

# Program 4

```
1 // This program has three functions: main, deep, and deeper
2 #include <iostream>
3 using namespace std;
4
5 //***************************************************************
6 // Definition of function deeper *
7 // This function displays a message. *
8 //***************************************************************
9
10 void deeper()
11 {
12 cout << "I am now inside the function deeper.\n";
13 }
14
15 //***************************************************************
16 // Definition of function deep *
17 // This function displays a message. *
18 //***************************************************************
19
```