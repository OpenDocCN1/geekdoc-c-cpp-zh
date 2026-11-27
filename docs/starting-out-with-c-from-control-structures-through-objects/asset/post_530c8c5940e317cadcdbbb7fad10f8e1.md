
### Program 4-11

```
// This program demonstrates the nested if statement.
#include <iostream>
using namespace std;
int main()
{
char employed, // Currently employed, Y or N
recentGrad; // Recent graduate, Y or N

// Is the user employed and a recent graduate?
cout << "Answer the following questions\n";
cout << "with either Y for Yes or ";
cout << "N for No.\n";
cout << "Are you employed? ";
cin >> employed;
cout << "Have you graduated from college ";
cout << "in the past two years? ";
cin >> recentGrad;

// Determine the user's loan qualifications.
if ( employed == 'Y' )
{
if ( recentGrad == 'Y' ) // Nested if
{
cout << "You qualify for the special ";
cout << "interest rate.\n";
}
else // Not a recent grad, but employed
{
cout << "You must have graduated from ";
cout << "college in the past two\n";
cout << "years to qualify.\n";
}
}
else // Not employed
{
cout << "You must be employed to qualify.\n";
}
return 0;
}
}
```

### Program Output with Example Input Shown in Bold

Answer the following questions
with either Y for Yes or N for No.
Are you employed? N [Enter]
Have you graduated from college in the past two years? Y [Enter]
You must be employed to qualify.
(program output continues)

### Program 4-11 (continued)

### Program Output with Different Example Input Shown in Bold

Answer the following questions with either Y for Yes or N for No.
Are you employed? Y [Enter]
Have you graduated from college in the past two years? N [Enter]
You must have graduated from college in the past two years to qualify.

### Program Output with Different Example Input Shown in Bold

Answer the following questions with either Y for Yes or N for No.
Are you employed? Y [Enter]
Have you graduated from college in the past two years? Y [Enter]
You qualify for the special interest rate.

In this version of the program, both if statements have else clauses that inform the user why he or she does not qualify for the special interest rate.

## Programming Style and Nested Decision Structures

For readability and easier debugging, it's important to use proper alignment and indentation in a set of nested if statements. This makes it easier to see which actions are performed by each part of the decision structure. For example, the following code is functionally equivalent to lines 21 through 38 in Program 4-11. Although this code is logically correct, it is very difficult to read, and would be very difficult to debug because it is not properly indented.

```
if ( employed == 'Y' )
{
if ( recentGrad == 'Y' ) // Nested if
{
cout << "You qualify for the special ";
cout << " interest rate.\n";
}
else // Not a recent grad, but employed
{
cout << "You must have graduated from ";
cout << "college in the past two\n";
cout << "years to qualify.\n";
}
}
else // Not employed
{
cout << "You must be employed to qualify.\n";
}
```

![](img/cb50af9c16179642c9b2f83307a76847_199_0.png)

Proper indentation and alignment also makes it easier to see which if and else clauses belong together, as shown in Figure 4-8.

### Figure 4-8

```
if (employed == 'Y') {
    if (recentGrad == 'Y') // Nested if
    {
        cout << "You qualify for the special ";
        cout << "interest rate.\n";
    }
    else // Not a recent grad, but employed
    {
        cout << "You must have graduated from ";
        cout << "college in the past two\n";
        cout << "years to qualify.\n";
    }
}
else // Not employed
{
    cout << "You must be employed to qualify.\n";
}
```

## Testing a Series of Conditions

In the previous example you saw how a program can use nested decision structures to test more than one condition. It is not uncommon for a program to have a series of conditions to test, and then perform an action depending on which condition is true. One way to accomplish this is to have a decision structure with numerous other decision structures nested inside it. For example, consider the program presented in the following In the Spotlight section.

## In the Spotlight:

### Multiple Nested Decision Structures

Dr. Suarez teaches a literature class and uses the following 10 point grading scale for all of his exams:

| Test Score | Grade |
| :--- | :--- |
| 90 and above | A |
| 80–89 | B |
| 70–79 | C |
| 60–69 | D |
| Below 60 | F |

He has asked you to write a program that will allow a student to enter a test score and then display the grade for that score. Here is the algorithm that you will use:

```
Ask the user to enter a test score.
Determine the grade in the following manner:
If the score is greater than or equal to 90, then the grade is A.
Otherwise, if the score is greater than or equal to 80, then the grade is B.
Otherwise, if the score is greater than or equal to 70, then the grade is C.
Otherwise, if the score is greater than or equal to 60, then the grade is D.
Otherwise, the grade is F
```

You decide that the process of determining the grade will require several nested decisions structures, as shown in Figure 4-9. Program 4-12 shows the code for the complete program. The code for the nested decision structures is in lines 17 through 45.

### Figure 4-9 Nested decision structure to determine a grade

![](img/cb50af9c16179642c9b2f83307a76847_201_0.png)

### Program 4-12

```
1 // This program uses nested if/else statements to assign a
2 // letter grade (A, B, C, D, or F) to a numeric test score.
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9 // Constants for grade thresholds
10 const int A_SCORE = 90,
11 B_SCORE = 80,
12 C_SCORE = 70,
13 D_SCORE = 60;
14
15 int testScore; // To hold a numeric test score
16
17 // Get the numeric test score.
18 cout << "Enter your numeric test score and I will\n";
19 cout << "tell you the letter grade you earned: ";
20 cin >> testScore;
21
22 // Determine the letter grade.
23 if (testScore >= A_SCORE)
24 {
25 cout << "Your grade is A \n";
26 }
27 else
28 {
29 if (testScore >= B_SCORE)
30 {
31 cout << "Your grade is B. \n";
32 }
33 else
34 {
35 if (testScore >= C_SCORE)
36 {
37 cout << "Your grade is C. \n";
38 }
39 else
40 {
41 if (testScore >= D_SCORE)
42 {
43 cout << "Your grade is D. \n";
44 }
45 else
46 {
47 cout << "Your grade is F. \n";
48 }
49 }
50 }
51 }
52 return 0;
53 }
54 }
```

Program Output with Example Input Shown in Bold
Enter your numeric test score and I will
tell you the letter grade you earned: 78 [Enter]
Your grade is C.

Program Output with Different Example Input Shown in Bold
Enter your numeric test score and I will
tell you the letter grade you earned: 84 [Enter]
Your grade is B.

### Checkpoint

myprogramminglab www.myprogramminglab.com

- 4.15 If you executed the following code, what would it display if the user enters 5? What if the user enters 15? What if the user enters 30? What if the user enters -12?

```
int number;
cout << "Enter a number: ";
cin >> number;

if (number > 0)
{
    cout << "Zero\n";
    if (number > 10)
    {
        cout << "Ten\n";
        if (number > 20)
        {
            cout << "Twenty\n";
        }
    }
}
```

## 4.6 The if/else if Statement

CONCEPT: The if/else if statement tests a series of conditions. It is often simpler to test a series of conditions with the if/else if statement than with a set of nested if/else statements.

Even though Program 4-12 is a simple example, the logic of the nested decision structure is fairly complex. In C++, and many other languages, you can alternately test a series of conditions using the if/else if statement. The if/else if statement makes certain types of nested decision logic simpler to write. Here is the general format of the if/else if statement:

![](img/cb50af9c16179642c9b2f83307a76847_203_0.png)

```
if (expression_1)
{
    statement
    statement
    etc.
} // If expression_1 is true these statements are executed, and the rest of the structure is ignored.
else if (expression_2)
{
    statement
    statement
    etc.
} // Otherwise, if expression_2 is true these statements are executed, and the rest of the structure is ignored.
Insert as many else if clauses as necessary
else
{
    statement
    statement
    etc.
} // These statements are executed if none of the expressions above are true.
```
