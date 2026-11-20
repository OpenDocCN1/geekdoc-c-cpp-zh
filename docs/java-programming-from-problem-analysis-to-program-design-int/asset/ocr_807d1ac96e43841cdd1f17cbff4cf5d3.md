4. Write a recursive function named sumSquares that returns the sum of the squares of the numbers from 0 to num, where num is a nonnegative int variable. Do not use global variables, use appropriate parameters. Also write a program to test your function.

5. Write a recursive method that finds and returns the sum of the elements of an int array. Also, write a program to test your method.

6. A palindrome is a string that reads the same both forward and backward. For example, the string “madam” is a palindrome. Write a program that uses a recursive method to check whether a string is a palindrome. Your program must contain a value-returning recursive method that returns true if the string is a palindrome and false otherwise. Use appropriate parameters in your method.

7. Write a program that uses a recursive method to print a string backward. Your program must contain a recursive method that prints the string backward. Use appropriate parameters in your method.

8. Write a recursive method, reverseDigits, that takes an integer as a parameter and returns the number with the digits reversed. Also, write a program to test your method.

9. Write a recursive method, power, that takes as parameters two integers x and y such that x is nonzero and returns x^y. You can use the following recursive definition to calculate x^y. If y >= 0:

```
power(x, y) = { 1 if y = 0
                x if y = 1
                x * power(x, y - 1) if y > 1 }
```

If y < 0: power(x, y) = 1 / power(x, -y) Also, write a program to test your method.

10. Greatest Common Divisor. Given two integers x and y, the following recursive definition determines the greatest common divisor of x and y, written gcd(x, y):

```
gcd(x, y) = { x if y = 0
              gcd(y, x % y) if y != 0 }
```

(Note: In this definition, % is the mod operator.) (This algorithm to determine the gcd of two integers is called the Euclidean algorithm.) Write a recursive method, gcd, that takes as parameters two integers and returns the greatest common divisor of the numbers. Also, write a program to test your method.