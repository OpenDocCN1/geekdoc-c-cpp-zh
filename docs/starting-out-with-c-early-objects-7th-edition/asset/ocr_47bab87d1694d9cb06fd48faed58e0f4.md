```
1 // This program uses the function namelslice
2 // to "cut off" the last name of a string that
3 // contains the user's first and last names.
4 #include <iostream>
5 #include <cstring>
6 using namespace std;
7
8 void namelslice(char []); // Function prototype
9
10 int main()
11 {
12 // Define array of char to hold name.
13 const int NAME_LENGTH = 41;
14 char name[NAME_LENGTH];
15
16 // Get user's first and last names.
17 cout << "Enter your first and last names, ";
18 cout << "separated by a space.\n";
19 cin.getline(name, NAME_LENGTH);
20
21 // Slice off the last name and print what is left.
22 namelslice(name);
23 cout << "Your first name is " << name << endl;
24 return 0;
25 }
26
27 //***************************************************************
28 // Definition of function namelslice. This *
29 // function accepts a character array as its argument. It *
30 // scans the array looking for a space. When it finds *
31 // one, it replaces it with a null terminator. *
32 //***************************************************************
33 void namelslice(char name[])
34 {
35 // Look for the end of the first name, indicated *
36 // by a space or a null terminator.
37 int i = 0;
38 while (name[i] != ' ' && name[i] != '\0')
39 i++;
40
41 // Insert null terminator.
42 if (name[i] == ' ')
43 name[i] = '\0';
44 }
```

Program Output with Example Input Shown in Bold
Enter your first and last names, separated by a space:
Jenny Jones[Enter]
Your first name is Jenny

The following loop in namelslice starts at the