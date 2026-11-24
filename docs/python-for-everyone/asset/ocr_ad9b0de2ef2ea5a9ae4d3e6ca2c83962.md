# P5.15 Write a recursive function

```
def reverse(string)
```

that computes the reverse of a string. For example, reverse("Flow") should return "wolf". Hint: Reverse the substring starting at the second character, then add the first character at the end. For example, to reverse "Flow", first reverse "low" to "wol", then add the "F" at the end.

# P5.16 Write a recursive function

```
def isPalindrome(string)
```

that returns True if string is a palindrome, that is, a word that is the same when reversed. Examples of palindromes are "deed", "rotor", or "aibohphobia". Hint: A word is a palindrome if the first and last letters match and the remainder is also a palindrome.

# P5.17 Use recursion to implement a function find(string, match) that tests whether match is contained in string:

```
b = find("Mississippi", "sip") # Sets b to true
```

Hint: If string starts with match, you are done. If not, consider the string that you obtain by removing the first character.

# P5.18 Use recursion to determine the number of digits in an integer n. Hint: If n < 10, it has one digit. Otherwise, it has one more digit than n / 10.

# P5.19 Use recursion to compute a^n, where n is a positive integer. Hint: If n is 1, then a^n = a. If n is even, then a^n = (a^(n/2))^2. Otherwise, a^n = a x a^(n-1).

# P5.20 Leap years. Write a function

```
def isLeapYear(year)
```

that tests whether a year is a leap year: that is, a year with 366 days. Exercise P3.27 describes how to test whether a year is a leap year. In this exercise, use multiple if statements and return statements to return the result as soon as you know it.

![](bbox=[0.07, 0.54, 0.22, 0.63])

# P5.21 In Exercise P3.28 you were asked to write a program to convert a number to its representation in Roman numerals.

At the time, you did not know how to eliminate duplicate code, and as a consequence the resulting program was rather long. Rewrite that program by implementing and using the following function:

```
def romanDigit(n, one, five, ten)
```

That function translates one digit, using the strings specified for the one, five, and ten values. You would call the function as follows:

```
romanOnes = romanDigit(n % 10, "I", "V", "X")
n = n / 10
romanTens = romanDigit(n % 10, "X", "L", "C")
...
```

![](bbox=[0.72, 0.63, 0.9, 0.73])

# Business P5.22 Write a function that computes the balance of a bank account with a given initial balance and interest rate, after a given number of years. Assume interest is compounded yearly.