However, we could have eliminated the result variable entirely and returned the expression num1 + num2, as shown in the following code:

```
int sum(int num1, int num2)
{
    return num1 + num2;
}
```

The prototype for a value-returning function follows the same conventions that we covered earlier. Here is the prototype for the sum function:

```
int sum(int num1, int num2);
```

# Calling a Value-Returning Function

Program 6-11 shows an example of how to call the sum function.

# Program 6-11

```
1 // This program uses a function that returns a value.
2 #include <iostream>
3 using namespace std;
4
5 // Function prototype
6 int sum(int num1, int num2);
7
8 int main()
9 {
10     int value1 = 20, // The first value
11         value2 = 40, // The second value
12         total; // Holds the returned total
13
14     // Call the sum function, passing the contents of
15     // value1 and value2 as arguments. Assign the return
16     // value to the total variable.
17     total = sum(value1, value2);
18
19     // Display the sum of the values
20     cout << "The sum of " << value1 << " and "
21         << value2 << " is " << total << endl;
22     return 0;
23 }
24
25 /***************************************************************
26 * sum *
27 * This function returns the sum of its two parameters. *
28 ***************************************************************/
29 int sum(int num1, int num2)
30 {
31     return num1 + num2;
32 }
```

# Program Output

The sum of 20 and 40 is 60