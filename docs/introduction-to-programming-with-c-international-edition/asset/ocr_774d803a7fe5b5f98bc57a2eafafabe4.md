The braces can be omitted if they enclose a single statement. For example, the following statements are equivalent.

![](bbox=[0.105, 0.145, 0.855, 0.24])

Listing 3.1 gives a program that prompts the user to enter an integer. If the number is a multiple of 5, display HiFive. If the number is even, display HiEven.

# LISTING 3.1 SimpleIfDemo.cpp

```
1 #include <iostream>
2 using namespace std;
3 
4 int main()
5 {
6     // Prompt the user to enter an integer
7     int number;
8 
9     cout << "Enter an integer: ";
10    cin >> number;
11 
12    if (number % 5 == 0)
13        cout << "HiFive" << endl;
14 
15    if (number % 2 == 0)
16        cout << "HiEven" << endl;
17 
18    return 0;
19 }
```

![](bbox=[0.105, 0.645, 0.805, 0.79])

The program prompts the user to enter an integer (line 9) and displays HiFive if it is multiple by 5 (lines 11–12) and HiEven if it is even (lines 14–15).

+   3.4 Write an if statement that assigns 1 to x if y is greater than 0.
+   3.5 Write an if statement that increases pay by 3% if score is greater than 90.