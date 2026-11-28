# 6.8 Returning a Boolean Value

CONCEPT: Functions may return true or false values.

Frequently there is a need for a function that tests an argument and returns a true or false value indicating whether or not a condition is satisfied. Such a function would return a bool value. For example, the isValid function shown below accepts an int argument and returns true if the argument is within the range of 1 through 100, or false otherwise.

```
bool isValid(int number)
{
    bool status;

    if (number >= 1 && number <= 100)
        status = true;
    else
        status = false;
    return status;
}
```

The following code shows an if/else statement that makes a call to the function:

```
int value = 20;
if (isValid(value))
    cout << "The value is within range.\n";
else
    cout << "The value is out of range.\n";
```

Because value equals 20, this code will display the message “The value is within range.” when it executes.

Program 6-13 shows another example of a function whose return type is bool. This program has a function named isEven, which returns true if its argument is an even number. Otherwise, the function returns false.

# Program 6-13

```
1 // This program uses a function that returns true or false.
2 #include <iostream>
3 using namespace std;
4
5 // Function prototype
6 bool isEven(int);
7
8 int main()
9 {
10    int val;    // the value to be tested
11
12    // Get a number from the user
13    cout << "Enter an integer and I will tell you ";
14    cout << "if it is even or odd: ";
15    cin >> val;
16
```