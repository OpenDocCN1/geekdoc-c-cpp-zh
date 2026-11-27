# 3.5 Type Casting

CONCEPT: Type casting allows you to perform manual data type conversion.

A type cast expression lets you manually promote or demote a value. The general format of a type cast expression is

```
static_cast<DataType>(Value)
```

where Value is a variable or literal value that you wish to convert and DataType is the data type you wish to convert Value to. Here is an example of code that uses a type cast expression:

```
double number = 3.7;
int val;
val = static_cast<int>(number);
```

This code defines two variables: number, a double, and val, an int. The type cast expression in the third statement returns a copy of the value in number, converted to an int. When a double is converted to an int, the fractional part is truncated so this statement stores 3 in val. The original value in number is not changed, however.

Type cast expressions are useful in situations where C++ will not perform the desired conversion automatically. Program 3-11 shows an example where a type cast expression is used to prevent integer division from taking place. The statement that uses the type cast expression is

# Program 3-11

```
1 // This program uses a type cast to avoid integer division.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7   int books; // Number of books to read
8   int months; // Number of months spent reading
9   double perMonth; // Average number of books per month
10
11   cout << "How many books do you plan to read? ";
12   cin >> books;
13   cout << "How many months will it take you to read them? ";
14   cin >> months;
15   perMonth = static_cast<double>(books) / months;
16   cout << "That is " << perMonth << " books per month.\n";
17   return 0;
18 }
```