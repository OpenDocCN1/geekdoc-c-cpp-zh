```
####
####
####
####
####
####
```

Use the following statement (in which input is a Scanner object) to read a character from the user at the keyboard:
// next() returns a String and charAt(0) gets the String's first character
char first = input.next().charAt(0);

# **6.20** *(Test for Leap Year)* Write an application that prompts the user to enter any year and uses a method called `isLeapYear` to check whether it is a leap year.

# **6.21** *(Beautifying Strings)* Write methods that accomplish each of the following tasks:

+   a) Check whether the string is terminated by a full stop, and if not, add a full stop.
+   b) Check whether the string starts with a capital letter, and if not, capitalize the first letter.
+   c) Use the methods developed in parts (a) and (b) to write a method beautifyString that receives a string from the user, and then calls the methods in (a) and (b) to make sure that the string is properly formatted, in other words, the string has a full stop at the end, and a capitalized first letter. Make sure you output the string after it has been beautified!

# **6.22** *(Temperature Conversions)* Implement the following integer methods:

+   a) Method Kelvin returns the Kelvin equivalent of a Celsius temperature, using the calculation Kelvin = Celsius + 273.15;
+   b) Method Celsius returns the Celsius equivalent of a Kelvin temperature, using the calculation Celsius = Kelvin - 273.15;
+   c) Use the methods from parts (a) and (b) to write an application that enables the user to enter a Kelvin temperature and display the Celsius equivalent, or, to enter a Celsius temperature and display the Kelvin equivalent.

# **6.23** *(Palindrome Numbers)* A positive integer is a palindrome if its value is the same after reversing the order of the digits in the number. For example, 12321 is a palindrome, but 12563 is not. Write a method that determines whether a number is a palindrome. Use this method in an application that determines whether a number entered by the user is a palindrome or not and prints the result to the console.

# **6.24** *(Perfect Numbers)* An integer number is said to be a perfect number if its factors, including 1 (but not the number itself), sum to the number. For example, 6 is a perfect number, because 6 = 1 + 2 + 3. Write a method isPerfect that determines whether parameter number is a perfect number. Use this method in an application that displays all the perfect numbers between 1 and 1000. Display the factors of each perfect number to confirm that the number is indeed perfect. Challenge the computing power of your computer by testing numbers much larger than 1000. Display the results.

# **6.25** *(Prime Numbers)* A positive integer is prime if it's divisible by only 1 and itself. For example, 2, 3, 5 and 7 are prime, but 4, 6, 8 and 9 are not. The number 1, by definition, is not prime.

+   a) Write a method that determines whether a number is prime.