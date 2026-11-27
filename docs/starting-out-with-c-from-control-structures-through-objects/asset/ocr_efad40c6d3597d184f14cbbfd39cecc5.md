# Program 5-20 (continued)

```
22 // Calculate the sum of the numbers.
23 sum = value1 + value2 + value3;
24
25 // Display the three numbers.
26 cout << "Here are the numbers:\n"
27 << value1 << " " << value2
28 << " " << value3 << endl;
29
30 // Display the sum of the numbers.
31 cout << "Their sum is: " << sum << endl;
32
33 return 0;
34 }
```

# Program Output

Here are the numbers:
10 20 30
Their sum is: 60

# Using Loops to Process Files

Although some programs use files to store only small amounts of data, files are typically used to hold large collections of data. When a program uses a file to write or read a large amount of data, a loop is typically involved. For example, look at the code in Program 5-21. This program gets sales amounts for a series of days from the user and writes those amounts to a file named Sales.txt. The user specifies the number of days of sales data he or she needs to enter. In the sample run of the program, the user enters sales amounts for five days. Figure 5-24 shows the contents of the Sales.txt file containing the data entered by the user in the sample run.

# Program 5-21

```
1 // This program reads data from a file.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5
6 int main()
7 {
8 ofstream outputFile; // File stream object
9 int numberOfDays; // Number of days of sales
10 double sales; // Sales amount for a day
11
12 // Get the number of days.
13 cout << "For how many days do you have sales? ";
14 cin >> numberOfDays;
15
```