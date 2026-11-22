Similar to `while` loop, since the test-expression is evaluated first before entering into the body of the loop, the looping construct is called **entry-controlled** or **pre-tested** looping construct. If the test-expression evaluates to false in the beginning itself, the body of the loop is not entered at all. The control is transferred to the first statement following the loop.

# EXAMPLE 1

The following segment of code finds the sum of the natural numbers up to 10:

```
sum = 0;
for(i = 1; i <= 10; i++)
    sum += i;
```

# EXAMPLE 2

The following segment of code finds the factorial of the number 5:

```
fact = 1;
for(i = 5; i >= 1; i--)
    fact *= i;
```

After getting familiarized with the syntax and examples of the usage of the `for` loop, we will now write some programs which make use of it.

# Program 6.5 To Find the Sum of First n Natural Numbers Using `for` Loop

```
#include <iostream.h>
#include <conio.h>

int main(void)
{
    int n, i, sum;

    cout << "Enter a number" << endl;
    cin >> n;

    sum = 0;
    for(i = 1; i <= n; i++)
        sum += i;

    cout << "Sum = " << sum;

    return 0;
}
```

# Input-Output:

Enter a number:
8
8
sum = 36

# Explanation

In Program 6.5, n, i and sum are declared to be variables of int type. n is to collect a natural number; i is to collect each natural number starting from 1 to n; sum is to collect the sum of natural numbers up to n.