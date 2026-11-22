# Functions

```
5 //********************************************************
6 // Definition of function first *
7 // This function displays a message. *
8 //********************************************************

9 void first()
10 {
11 cout << "I am now inside the function first.\n";
12 }

13 //********************************************************
14 // Definition of function second *
15 // This function displays a message. *
16 //********************************************************

17 void second()
18 {
19 cout << "I am now inside the function second.\n";
20 }

21 //********************************************************
22 // Function main *
23 //********************************************************

24 int main()
25 {
26 cout << "I am starting in function main.\n";
27 first(); // Call function first
28 second(); // Call function second
29 cout << "Back in function main again.\n";
30 return 0;
31 }
```

# Program Output

I am starting in function main.
I am now inside the function first.
I am now inside the function second.
Back in function main again.

In lines 32 and 33 of Program 3, function main contains a call to first and a call to second:

first();
second();

Each call statement causes the program to branch to a function and then back to main when the function is finished. Figure 4 illustrates the paths taken by the program.