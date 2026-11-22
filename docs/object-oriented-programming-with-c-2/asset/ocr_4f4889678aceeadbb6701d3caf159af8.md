If test-expression evaluates to true, statements-1 will be executed, and statements-2 will be skipped. On the other hand, if it evaluates to false, statements-2 will get executed, statements-1 will be skipped. Thus, if-else structure acts as a selector of one block of statements out of two blocks.

The set of statements enclosed within the braces following if is called if-block and the set of statements enclosed within the braces following else is called else-block.

# EXAMPLE 1

```
if (a > b)
    cout << "a is larger than b";
else
    cout << "a is not larger than b";
```

If a is greater than b then the message "a is larger than b" will be displayed, otherwise the message "a is not larger than b" will be displayed.

# EXAMPLE 2

```
if (n % 2)
    cout << "n is odd";
else
    cout << "n is even";
```

Here if n% 2 evaluates to true "n is odd" is displayed. Otherwise "n is even" is displayed.

# Program 5.3 To Illustrate if-else Statement

```
#include <iostream.h>
int main(void)
{
    int number, rem;
    cout << "Enter a number" << endl;
    cin >> number;
    rem = number % 2;
    if (rem == 0)
        cout << number << "is even";
    else
        cout << number << "is odd";
    return 0;
}
```

# Input-Output:

Enter a number:
4
4 is even

# Explanation

In Program 5.3, number and rem are declared to be variables of int type. The variable number is to collect a number (input); rem is to collect the remainder after division of number by 2. The value of rem