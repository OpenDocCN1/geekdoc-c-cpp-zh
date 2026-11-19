two characters differ (line 23). In this case, the break statement is used to exit the while loop (line 24). If the loop terminates when low >= high, isPalindrome is true, which indicates that the string is a palindrome.

# 5.11 Case Study: Displaying Prime Numbers

This section presents a program that displays the first 50 prime numbers in 5 lines, each containing 10 numbers.

An integer greater than 1 is prime if its only positive divisor is 1 or itself. For example, 2, 3, 5, and 7 are prime numbers, but 4, 6, 8, and 9 are not.

The program can be broken into the following tasks:

+   - Determine whether a given number is prime.
+   - For number = 2, 3, 4, 5, 6, ..., test whether it is prime.
+   - Count the prime numbers.
+   - Display each prime number, and display ten numbers per line.

Obviously, you need to write a loop and repeatedly test whether a new number is prime. If the number is prime, increase the count by 1. The count is 0 initially. When it reaches 50, the loop terminates.

Here is the algorithm:

```
Set the number of prime numbers to be printed as
Set a constant NUMBER_OF_PRIMES;
Use count to track the number of prime numbers and
set an initial count to 0;
Set an initial number to 2;

while (count < NUMBER_OF_PRIMES)
{
  Test whether number is prime;

  if number is prime
  {
    Display the prime number and increase the count;
  }

  Increment number by 1;
}
```

To test whether a number is prime, check whether it is divisible by 2, 3, 4, up to number/2. If a divisor is found, the number is not a prime. The algorithm can be described as follows:

```
Use a bool variable isPrime to denote whether
the number is prime; Set isPrime to true initially;

for (int divisor = 2; divisor <= number / 2; divisor++)
{
  if (number % divisor == 0)
  {
    Set isPrime to false
    Exit the loop;
  }
}
```

The complete program is given in Listing 5.17.