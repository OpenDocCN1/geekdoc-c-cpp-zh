The purpose of this function is to double the variable pointed to by val1 with the following statement:

```
*val1 = 2;
```

When val1 is dereferenced, the *= operator works on the variable pointed to by val1. This statement multiplies the original variable, whose address is stored in val1, by two. Of course, when the function is called, the address of the variable that is to be doubled must be used as the argument, not the variable itself.

Here is an example of a call to the doubleValue function:

```
doubleValue(&number);
```

This statement uses the address operator (&) to pass the address of number into the val1 parameter. After the function executes, the contents of number will have been multiplied by two.

The use of this function is illustrated in Program 10-11.

# Program 10-11

```
1 // This program uses two functions that accept
2 // addresses of variables as arguments.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototypes
7 void getNumber(int *);
8 void doubleValue(int *);
9
10 int main()
11 {
12 int number;
13
14 // Call getNumber and pass the address of number
15 getNumber(&number);
16
17 // Call doubleValue and pass the address of number
18 doubleValue(&number);
19
20 // Display the value in number
21 cout << "That value doubled is " << number << endl;
22 return 0;
23 }
24
25 //********************************************************
26 // Definition of getNumber. The parameter, input, is a *
27 // pointer. This function asks the user for a number. *
28 // The value entered is stored in the variable *
29 // pointed to by input. *
30 //********************************************************
31
```