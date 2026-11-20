
```c
printf ( "This is a game\n" ) ;
else
printf ( "You have to play it\n" ) ;
return 0 ;
}
```

## [C] Attempt the following:

- (a) If cost price and selling price of an item are input through the keyboard, write a program to determine whether the seller has made profit or incurred loss. Also determine how much profit he made or loss he incurred.
- (b) Any integer is input through the keyboard. Write a program to find out whether it is an odd number or even number.
- (c) Any year is input through the keyboard. Write a program to determine whether the year is a leap year or not.
  - (Hint: Use the % (modulus) operator)
- (d) According to the Gregorian calendar, it was Monday on the date 01/01/01. If any year is input through the keyboard write a program to find out what is the day on 1st January of this year.
- (e) A five-digit number is entered through the keyboard. Write a program to obtain the reversed number and to determine whether the original and reversed numbers are equal or not.
- (f) If the ages of Ram, Shyam and Ajay are input through the keyboard, write a program to determine the youngest of the three.
- (g) Write a program to check whether a triangle is valid or not, when the three angles of the triangle are entered through the keyboard. A triangle is valid if the sum of all the three angles is equal to 180 degrees.
- (h) Write a program to find the absolute value of a number entered through the keyboard.
- (i) Given the length and breadth of a rectangle, write a program to find whether the area of the rectangle is greater than its perimeter. For example, the area of the rectangle with length = 5 and breadth = 4 is greater than its perimeter.
- (j) Given three points (x1, y1), (x2, y2) and (x3, y3), write a program to check if all the three points fall on one straight line.
- (k) Given the coordinates (x, y) of center of a circle and its radius, write a program that will determine whether a point lies inside the circle, on the circle or outside the circle. (Hint: Use `sqrt()` and `pow()` functions)
- (l) Given a point (x, y), write a program to find out if it lies on the X-axis, Y-axis or on the origin.

## 4 More Complex Decision Making

- Use of Logical Operators
  - The else if Clause
  - The ! Operator
  - Hierarchy of Operators Revisited
- A Word of Caution
- The Conditional Operators
- Summary
- Exercise

![](img/ba4d03fb54edbb0717add6d6c33d7c02_75_0.png)

We all face situations in real-life where the action that we carry out is based on multiple conditions. For example, I will join a company if the company allocates a metro location, gives me a good pay package and permits a joining period of 4 weeks. In programming too action performed may be based on result of multiple conditions. Such programming situations can be handled elegantly using Logical Operators. This chapter also explores the use of another type of operators called Conditional Operators.

### Use of Logical Operators

C allows usage of three logical operators, namely, &&, || and !. These are to be read as ‘AND’, ‘OR’ and ‘NOT’, respectively.

There are several things to note about these logical operators. Most obviously, two of them are composed of double symbols: || and &&. Don’t use the single symbol | and &. These single symbols also have a meaning. They are bitwise operators, which we would examine in Chapter 21.

The first two operators, && and ||, allow two or more conditions to be combined in an if statement. Let us see how they are used in a program. Consider the following example:

Example 4.1: The marks obtained by a student in 5 different subjects are input through the keyboard. The student gets a division as per the following rules: Percentage above or equal to 60 - First division Percentage between 50 and 59 - Second division Percentage between 40 and 49 - Third division Percentage less than 40 - Fail Write a program to calculate the division obtained by the student. There are two ways in which we can write a program for this example. These methods are given below.

```c
/* Method - 1 */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects ");
    scanf("%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) * 100 / 500;

    if (per >= 60)
        printf("First division\n");
    else
    {
        if (per >= 50)
            printf("Second division\n");
        else
        {
            if (per >= 40)
                printf("Third division\n");
            else
                printf("Fail\n");
        }
    }

    return 0;
}
```

This is a straightforward program. Observe that the program uses nested if-else. Though the program works fine, it has three disadvantages:

- (a) As the number of conditions go on increasing the level of indentation also goes on increasing. As a result, the whole program creeps to the right. So much so that entire program is not visible on the screen. So if something goes wrong with the program locating what is wrong where becomes difficult.
- (b) Care needs to be exercised to match the corresponding ifs and elses.
- (c) Care needs to be exercised to match the corresponding pair of braces.

All these three problems can be eliminated by usage of ‘Logical Operators’. The following program illustrates this:

```c
/* Method - II */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;

    printf("Enter marks in five subjects ");
    scanf("%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5);

    per = (m1 + m2 + m3 + m4 + m5) / 500 * 100;

    if (per >= 60)
        printf("First division\n");

    if ((per >= 50) && (per < 60))
        printf("Second division\n");

    if ((per >= 40) && (per < 50))
        printf("Third division\n");

    if (per < 40)
        printf("Fail\n");

    return 0;
}
```

As can be seen from the second if statement, the && operator is used to combine two conditions. 'Second division' gets printed if both the conditions evaluate to true. If one of the conditions evaluate to false then the whole thing is treated as false.

Two distinct advantages can be cited in favor of this program:

- (a) The matching (or do I say mismatching) of the ifs with their corresponding elses gets avoided, since there are no elses in this program.
- (b) In spite of using several conditions, the program doesn't creep to the right. In the previous program the statements went on creeping to the right. This effect becomes more pronounced as the number of conditions goes on increasing. This would make the task of matching the ifs with their corresponding elses and matching of opening and closing braces much more difficult.

There is a negative side to the program too. Even if the first condition turns out to be true, still all other conditions are checked. This will increase the time of execution of the program. This can be avoided using the else if clause discussed in the next section.

### The else if Clause

There is one more way in which we can write program for Example 4.1. This involves usage of else if blocks as shown below.

```c
/* else if ladder demo */
#include <stdio.h>
int main( )
{
    int m1, m2, m3, m4, m5, per ;

    per = ( m1+ m2 + m3 + m4+ m5 ) / 500 * 100 ;

    if ( per >= 60 )
        printf ( "First division\n" ) ;
    else if ( per >= 50 )
        printf ( "Second division\n" ) ;
    else if ( per >= 40 )
        printf ( "Third division\n" ) ;
    else
        printf ( "Fail\n" ) ;

    return 0 ;
}
```

You can note that this program reduces the indentation of the statements. In this case, every else is associated with its previous if. The last else goes to work only if all the conditions fail. Also, if a condition is satisfied, other conditions below it are not checked. Even in else if ladder, the last else is optional.

Note that the else if clause is nothing different. It is just a way of rearranging the else with the if that follows it. This would be evident if you look at the following code:

```c
/* code using ifs */
/* if ( i == 2 )
    printf ( "With you..." ) ;
else
{
```
