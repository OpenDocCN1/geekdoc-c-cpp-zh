Because the values entered by the user are being stored in vector elements that already exist, the program uses the array subscript operator [], as shown in the following statements, which appear in lines 22 and 25:

```
cin >> hours[index];
cin >> payRate[index];
```

# Using the push_back Member Function

You cannot use the [ ] operator to access a vector element that does not exist. To store a value in a vector that does not have a starting size, or that is already full, use the push_back member function. The push_back member function accepts a value as an argument, and stores that value after the last element in the vector. (It pushes the value onto the back of the vector.) Here is an example:

```
numbers.push_back(25);
```

Assuming numbers is a vector of ints, this statement stores 25 as the last element. If numbers is full, the statement creates a new last element, and stores 25 in it. If there are no elements in numbers, this statement creates an element and stores 25 in it.

Program 7-23 is a modification of Program 7-22. This version, however, allows the user to specify the number of employees. The two vectors, hours and payRate, are defined without starting sizes. Because these vectors have no starting elements, the push_back member function is used to store values in the vectors.

# Program 7-23

```
1 // This program stores, in two arrays, the hours worked by 5
2 // employees, and their hourly pay rates.
3 #include <iostream>
4 #include <iomanip>
5 #include <vector> // Needed to define vectors
6 using namespace std;
7
8 int main()
9 {
10 vector<int> hours; // hours is an empty vector
11 vector<double> payRate; // payRate is an empty vector
12 int numEmployees; // The number of employees
13 int index; // Loop counter
14
15 // Get the number of employees.
16 cout << "How many employees do you have? ";
17 cin >> numEmployees;
18
19 // Input the payroll data.
20 cout << "Enter the hours worked by " << numEmployees;
21 cout << " employees and their hourly rates.\n";
```