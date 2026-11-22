# Program 10 (continued)

Program Output with Example Input Shown In Bold

This program calculates either hourly wages or
sales commission.
Enter H for hourly wages or C for commission: C [Enter]
What are the total sales for this employee? 12000 [Enter]
Gross pay: $1200.00

NOTE: Notice the anonymous union in Program 10 is declared inside function main.
If an anonymous union is declared globally (outside all functions), it must be declared
static. This means the word static must appear before the word union.

# Checkpoint

+   16 Declare a union named ThreeTypes with the following members:
+   letter: A character
+   whole: An integer
+   real: A double
+   
+   17 Write the definition for an array of 50 of the ThreeTypes structures you declared
+   in Question 16.
+   
+   18 Write a loop that stores the floating point value 2.37 in all the elements of the
+   array you defined in Question 17.
+   
+   19 Write a loop that stores the character 'A' in all the elements of the array you
+   defined in Question 17.
+   
+   20 Write a loop that stores the integer 10 in all the elements of the array you defined
+   in Question 17.

# 12 Enumerated Data Types

CONCEPT: An enumerated data type is a programmer-defined data type. It consists
of values known as enumerators, which represent integer constants.

Using the enum key word you can create your own data type and specify the values that
belong to that type. Such a type is known as an enumerated data type. Here is an example
of an enumerated data type declaration:

```
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
```

An enumerated type declaration begins with the key word enum, followed by the name of
the type, followed by a list of identifiers inside braces, and is terminated with a semi-
colon. The example declaration creates an enumerated data type named day. The identifiers
MONDAY, TUESDAY, WEDNESDAY, THURSDAY, and FRIDAY, which are listed inside the braces,