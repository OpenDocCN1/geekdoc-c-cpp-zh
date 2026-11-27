cin.getline to read all of a program’s input, including numbers. When numeric input is needed, it is read into a char array as a string, and then converted to the appropriate numeric data type. Because you aren’t mixing cin >> with cin.getline, the problem of the remaining newline character doesn’t exist. Program 10-8 shows an example.

# Program 10-8

```
1 // This program demonstrates how the getline function can
2 // be used for all of a program's input.
3 #include <iostream>
4 #include <cstdlib>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 const int INPUT_SIZE = 81; // Size of input array
11 const int NAME_SIZE = 30; // Size of name array
12 char input[INPUT_SIZE]; // To hold a line of input
13 char name[NAME_SIZE]; // To hold a name
14 int idNumber; // To hold an ID number
15 int age; // To hold an age
16 double income; // To hold income
17
18 // Get the user's ID number.
19 cout << "What is your ID number? ";
20 cin.getline(input, INPUT_SIZE); // Read as a string
21 idNumber = atoi(input); // Convert to int
22
23 // Get the user's name. No conversion necessary.
24 cout << "What is your name? ";
25 cin.getline(name, NAME_SIZE);
26
27 // Get the user's age.
28 cout << "How old are you? ";
29 cin.getline(input, INPUT_SIZE); // Read as a string
30 age = atoi(input); // Convert to int
31
32 // Get the user's income.
33 cout << "What is your annual income? ";
34 cin.getline(input, INPUT_SIZE); // Read as a string
35 income = atof(input); // Convert to double
36
37 // Show the resulting data.
38 cout << setprecision(2) << fixed << showpoint;
39 cout << "Your name is " << name
40 << ", you are " << age
41 << " years old,\nand you make $"
42 << income << " per year.\n";
43
44 return 0;
45 }
```