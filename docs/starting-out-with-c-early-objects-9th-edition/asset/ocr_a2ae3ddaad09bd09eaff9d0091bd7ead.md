```
{
   T temp = a;
   a = b;
   b = temp;
}
```

Such a template function is available in the libraries that come with standard C++ compilers. The function is declared in the algorithm header file. Program 16-7 demonstrates the use of this library template function to swap the contents of pairs of variables.

# Program 16-7

```
1 // This program demonstrates the use of the swap
2 // function template.
3 #include <iostream>
4 #include <string>
5 #include <algorithm> // Needed for swap
6 using namespace std;
7
8 int main()
9 {
10 // Get and swap two chars
11 char firstChar, secondChar;
12 cout << "Enter two characters: ";
13 cin >> firstChar >> secondChar;
14 swap(firstChar, secondChar);
15 cout << firstChar << " " << secondChar << endl;
16
17 // Get and swap two ints
18 int firstInt, secondInt;
19 cout << "Enter two integers: ";
20 cin >> firstInt >> secondInt;
21 swap(firstInt, secondInt);
22 cout << firstInt << " " << secondInt << endl;
23
24 // Get and swap two strings
25 cout << "Enter two strings: ";
26 string firstString, secondString;
27 cin >> firstString >> secondString;
28 swap(firstString, secondString);
29 cout << firstString << " " << secondString << endl;
30 return 0;
31 }
```

# Program Output With Example Input Shown in Bold

Enter two characters: a b[Enter]
b a
Enter two integers: 12 45[Enter]
45 12
Enter two strings: Ronald Reagan[Enter]
Reagan Ronald