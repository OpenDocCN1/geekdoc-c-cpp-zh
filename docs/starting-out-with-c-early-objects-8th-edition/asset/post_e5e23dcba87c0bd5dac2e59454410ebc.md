
## Program 5-1 (continued)

```
int number = 1;
while (number <= 5)
{
    cout << "Hello ";
    number = number + 1;
}
cout << "\nThat's all!\n";
return 0;
}
```

## Program Output

```
Hello Hello Hello Hello Hello
That's all!
```

Let's take a closer look at this program. In line 7 an integer variable number is defined and initialized with the value 1. In line 9 the while loop begins with this statement:

```
while (number <= 5)
```

This statement tests the variable number to determine whether its value is less than or equal to 5. Because it is, the statements in the body of the loop (lines 11 and 12) are executed:

```
cout << "Hello ";
number = number + 1;
```

The statement in line 11 prints the word “Hello”. The statement in line 12 adds one to number, giving it the value 2. This is the last statement in the body of the loop, so after it executes the loop starts over. It tests the expression number <= 5 again, and because it is still true, the statements in the body of the loop are executed again. This cycle repeats until the value of number equals 6, making the expression number <= 5 false. Then the loop is exited. This is illustrated in Figure 5-2.

## Figure 5-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_271_0.png)

Each execution of a loop is known as an iteration. This loop will perform five iterations before the expression number <= 5 is tested and found to be false, causing the loop to terminate. The program then resumes execution at the statement immediately following the loop. A variable that controls the number of times a loop iterates is referred to as a _loop control variable_. In the example we have just seen, `number` is the loop control variable.

## while Is a Pretest Loop

The while loop is a _pretest_ loop. This means it tests its condition before each iteration. If the test expression is false to start with, the loop will never iterate. So if you want to be sure a while loop executes at least once, you must initialize the relevant data in such a way that the test expression starts out as true. For example, notice the variable definition of `number` in line 7 of Program 5-1:

```
int number = 1;
```

The `number` variable is initialized with the value 1. If `number` had been initialized with a value greater than 5, as shown in the following program segment, the loop would never execute:

```
int number = 6;
while (number <= 5)
{
    cout << "Hello ";
    number = number + 1;
}
```

## Infinite Loops

In all but rare cases, a loop must include a way to terminate. This means that something inside the loop must eventually make the test expression false. The loop in Program 5-1 stops when the expression `number <= 5` becomes false.

If a loop does not have a way of stopping, it is called an _infinite loop_. Infinite loops keep repeating until the program is interrupted. Here is an example:

```
int number = 1;
while (number <= 5)
{
    cout << "Hello ";
}
```

This is an infinite loop because it does not contain a statement that changes the value of the `number` variable. Each time the expression `number <= 5` is tested, `number` will still have the value 1.

## Be Careful with Semicolons

It's also possible to create an infinite loop by accidentally placing a semicolon after the first line of the while loop. Here is an example:

```
int number = 1;
while (number <= 5); // This semicolon is an ERROR!
{
    cout << "Hello ";
    number = number + 1;
}
```

The semicolon at the end of the first line is interpreted as a null statement and disconnects the while statement from the block that comes after it. To the compiler, this loop looks like this:

```
while (number <= 5);
```

This while loop will continue executing the null statement, which does nothing, forever. The program will appear to have “gone into space” because there is nothing to display screen output or show any activity.

## Don't Forget the Braces

If you write a loop that conditionally executes a block of statements, don’t forget to enclose all of the statements in a set of braces. If the braces are accidentally left out, the while statement conditionally executes only the very next statement. For example, look at the following code.

```
int number = 1;
// This loop is missing its braces!
while (number <= 5)
    cout << "Hello ";
    number = number + 1;
```

In this code, the body of the while loop ends with the cout statement. The statement that increases the value of number is not in the body of the loop, so the value of number remains 1, and the loop test condition remains true forever. The loop will print “Hello” over and over again, until the user stops the program.

## Don't Confuse = with ==

Another common pitfall with loops is accidentally using the = operator when you intend to use the == operator. The following is an infinite loop because the test expression assigns 1 to remainder each time it is evaluated rather than testing if remainder is equal to 1:

```
while (remainder = 1) // Error: Notice the assignment.
{
    cout << "Enter a number: ";
    cin >> num;
    remainder = num % 2;
}
```

Remember, any nonzero value is evaluated as true.

## Programming Style and the while Loop

It’s possible to create loops that look like this:

```
while (number <= 5) { cout << "Hello "; number = number + 1; }
```

Avoid this style of programming, however. The programming layout style you should use with the while loop is similar to that of the if statement:

- If there is only one statement repeated by the loop, it should appear on the line after the while statement and be indented one level.
- If the loop repeats a block of statements, the block should begin on the line after the while statement, and each line inside the braces should be indented.

In general, you’ll find a similar layout style being used with the other types of loops presented in this chapter.

Now that you understand the while loop, let's see how it can be used in a useful situation. Program 5-2 revises Program 4-9 from the previous chapter to compute letter grades for multiple students.

## Program 5-2

```cpp
// This program uses a loop to compute letter grades for multiple students.
#include <iostream>
using namespace std;

int main()
{
   // Create named constants to hold minimum scores for each letter grade
   const int MIN_A_SCORE = 90,
              MIN_B_SCORE = 80,
              MIN_C_SCORE = 70,
              MIN_D_SCORE = 60,
              MIN_POSSIBLE_SCORE = 0;

   int numStudents,       // The total number of students
       student,           // The current student being processed
       testScore;         // Current student's numeric test score
   char grade;            // Current student's letter grade
   bool goodScore = true;

   // Get the number of students
   cout << "How many students do you have grades for? ";
   cin >> numStudents;

   // Initialize the loop control variable
   student = 1;

   // Loop once for each student
   while (student <= numStudents)
   {
      // Get this student's numeric score
      cout << "\nEnter the numeric test score for student #"
           << student << ": ";
      cin >> testScore;

      // Determine the letter grade
      if (testScore >= MIN_A_SCORE)
         grade = 'A';
      else if (testScore >= MIN_B_SCORE)
         grade = 'B';
      else if (testScore >= MIN_C_SCORE)
         grade = 'C';
      else if (testScore >= MIN_D_SCORE)
         grade = 'D';
      else if (testScore >= MIN_POSSIBLE_SCORE)
         grade = 'F';
      else
         goodScore = false; // The score was below 0
   }
```

## Program 5-2 (continued)

```cpp
// Display the letter grade
if (goodScore)
   cout << "The letter grade is " << grade << ".\n";
else
   cout << "The score cannot be below zero. \n";

// Set student to the next student
student = student + 1;
}
return 0;
}
```

Program Output with Example Input Shown in Bold
How many students do you have grades for? 3[Enter]
Enter the numeric test score for student #1: 88[Enter]
The letter grade is B.
Enter the numeric test score for student #2: 70[Enter]
The letter grade is C.
Enter the numeric test score for student #3: 93[Enter]
The letter grade is A.

Let's take a look at some of the key features of Program 5-2. The loop header for the while loop is on line 28. The body of the loop, which contains the statements to be executed each time the loop iterates, is contained between the braces on lines 29 and 57. The loop control variable is student, and it is initialized to 1 on line 25, before the loop. Notice that this variable is changed on line 56, inside the loop. This is very important. Because it is increased by one each time through the loop, it will eventually become greater than numStudents, and the loop will be exited. While the primary purpose of a loop control variable is to control the number of loop iterations, it can also be used for other purposes. Notice how Program 5-2 displays its current value as part of the prompt to the user on lines 31 and 32.

## Checkpoint

- 5.1 How many lines will each of the following while loops display?
- A) int count = 1;
- while (count < 5)
- { cout << "My favorite day is Sunday \n";
- count = count + 1;
- }
