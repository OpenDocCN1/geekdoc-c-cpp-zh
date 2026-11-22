```
sum += rem;
n /= 10;
}
/* Finding the sum of the digits of n ends */
cout << "sum = " << sum;
return 0;
}
```

# Input-Output:

Enter an integer
156
Sum = 12

# Explanation

In Program 6.2, n, rem and sum are declared to be variables of int type. The variable n is to collect an integer value (input). The variable sum is to collect the sum of the digits of the integer value in n and it is initialized to zero.

The following segment of the program is responsible for extracting each digit in n and adding the digit, collected by the variable rem, to the variable sum.

```
while (n > 0)
{
    rem = n % 10;
    sum += rem;
    n /= 10;
}
```

The loop is exited once the value in n becomes zero by which time the variable sum has collected the sum of all the digits in it. The value in sum is then displayed.

A number is said to be a prime number if it is not divisible by any other number other than 1 and itself.

# EXAMPLE

+   5 is a prime number
+   7 is a prime number

To find whether a number n is prime or not, we need to check whether any number within the range 2 to n/2 divides n exactly or not. If none of the numbers within the range divides n, we conclude that n is prime. Otherwise we conclude that n is not prime.

# Program 6.3 To Find Whether a Number is a Prime Number or Not

```
#include <iostream.h>
int main(void)
{
    int number, k, flag, rem;
```