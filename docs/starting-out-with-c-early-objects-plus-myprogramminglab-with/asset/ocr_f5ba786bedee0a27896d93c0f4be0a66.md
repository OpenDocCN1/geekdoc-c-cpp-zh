versions of the sum function in Program 16-10. The first version accepts two arguments, and the second version accepts three.

# Program 16-10

```
1 // This program demonstrates an overloaded function template.
2 #include <iostream>
3 using namespace std;
4 
5 template <class T>
6 T sum(T val1, T val2)
7 {
8 return val1 + val2;
9 }
10 
11 template <class T>
12 T sum(T val1, T val2, T val3)
13 {
14 return val1 + val2 + val3;
15 }
16 
17 int main()
18 {
19 double num1, num2, num3;
20 
21 cout << "Enter two values: ";
22 cin >> num1 >> num2;
23 cout << "Their sum is " << sum(num1, num2) << endl;
24 cout << "Enter three values: ";
25 cin >> num1 >> num2 >> num3;
26 cout << "Their sum is " << sum(num1, num2, num3) << endl;
27 return 0;
28 }
```

# Program Output with Example Input Shown in Bold

```
Enter two values: 12.5 6.9[Enter]
Their sum is 19.4
Enter three values: 45.76 98.32 10.51[Enter]
Their sum is 154.59
```

There are other ways to perform overloading with function templates as well. For example, a program might contain a regular (non-template) version of a function as well as a template version. As long as each has a different parameter list, they can coexist as overloaded functions.

# Defining Template Functions

In defining template functions, it may be helpful to start by writing a non-template version of the function, and then converting it to a template after it has been tested. The conversion is then achieved by prefixing the function definition with an appropriate template header, say

```
template <class T>
```

and then systematically replacing the relevant type with the generic type T. We followed a similar procedure in defining the template for the swap function.