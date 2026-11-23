
We already discussed the ask-before-iterating technique. You can use it for loops other than input loops, but the most common use for this technique is for processing input.

Earlier in this section we discussed input loops that end when a sentinel value is read. In our example, the program read nonnegative integers into a variable called number. When number received a negative value, that indicated the end of the input; the negative value was the sentinel value. This is an example of a more general technique known as exit on a flag condition. A variable that changes value to indicate that some event has taken place is often called a flag. In our example input loop, the flag was the variable number; when it becomes negative, that indicates that the input list has ended.

Ending a file input loop by running out of input is another example of the exit-on-a-flag technique. In this case the flag condition is determined by the system. The system keeps track of whether or not input reading has reached the end of a file.

A flag can also be used to terminate loops other than input loops. For example, the following sample loop can be used to find a tutor for a student. Students in the class are numbered starting with 1. The loop checks each student number to see if that student received a high grade and stops the loop as soon as a student with a high grade is found. For this example, a grade of 90 or more is considered high. The code compute_grade(n) is a call to a user-defined function. In this case, the function will execute some code that will compute a numeric value from 0 to 100 that corresponds to student n's grade. The numeric value then is copied into the variable grade. Chapter 4 discusses functions in more detail.

```
int n = 1;
grade = compute_grade(n);
while (grade < 90)
{
    n++;
    grade = compute_grade(n);
}
cout << "Student number " << n << " may be a tutor.\n"
     << "This student has a score of " << grade << endl;
```

In this example, the variable grade serves as the flag.

The previous loop indicates a problem that can arise when designing loops. What happens if no student has a score of 90 or better? The answer depends on the definition for the function compute_grade. If grade is defined for all positive integers, it could be an infinite loop. Even worse, if grade is defined to be, say, 100 for all arguments n that are not students, then it may try to make a tutor out of a nonexistent student. In any event, something will go wrong. If there is a danger of a loop turning into an infinite loop or even a danger of it iterating more times than is sensible, then you should include a check to see that the loop is not iterated too many times. For example, a better condition for our example loop is the following, where the variable number_of_students has been set equal to the number of students in the class:

```
int n = 1;
grade = compute_grade(n);
while ((grade < 90) && (n < number_of_students))
{
    n++;
    grade = compute_grade(n);
}
if (grade >= 90)
    cout << "Student number " << n << " may be a tutor.\n"
        << "This student has a score of " << grade << endl;
else
    cout << "No student has a high score.";
```

![](img/298fcbdcc3d8829b3c53e1cb0b8e9bd9_189_0.png)

## Nested Loops

The program in Display 3.15 was designed to help track the reproduction rate of the green-necked vulture, an endangered species. In the district where this vulture survives, conservationists annually perform a count of the number of eggs in green-necked vulture nests. The program in Display 3.15 takes the reports of each of the conservationists in the district and calculates the total number of eggs contained in all the nests they observed.

Each conservationist's report consists of a list of numbers. Each number is the count of the number of eggs observed in one green-necked vulture nest. The void function named get_one_total reads in the report of one conservationist and calculates the total number of eggs found by this conservationist. The list of numbers for each conservationist has a negative number added to the end of the list. This serves as a sentinel value. The function call to get_one_total is included in a for loop so that this function is called once for each conservationist report.

The body of a loop may contain any kind of statement, so it is possible to have loops nested within loops (as well as eggs nested within nests). The program in Display 3.15 contains a loop within a loop. The nested loop in Display 3.15 is executed once for each value of count from 1 to number_of_reports. For each such iteration of the outer for loop there is one complete execution of the inner while loop. In Chapter 4 we'll use subroutines to make the program in Display 3.15 more readable.

## DISPLAY 3.15 Explicitly Nested Loops (part 1 of 2)

```
1 //Determines the total number of green-necked vulture eggs
2 //counted by all conservationists in the conservation district.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8     cout << "This program tallies conservationist reports\n"
9         << "on the green-necked vulture.\n"
```

## DISPLAY 3.15 Explicitly Nested Loops (part 2 of 2)

```
<< "Each conservationist's report consists of\n"
<< "a list of numbers. Each number is the count of\n"
<< "the eggs observed in one\n"
<< "green-necked vulture nest.\n"
<< "This program then tallies\n"
<< "the total number of eggs.\n";
int number_of_reports;
cout << "How many conservationist reports are there? ";
cin >> number_of_reports;
int grand_total = 0, subtotal, count;
for (count = 1; count <= number_of_reports; count++)
{
    cout << endl << "Enter the report of "
        << "conservationist number " << count << endl;
    cout << "Enter the number of eggs in each nest.\n"
         << "Place a negative integer at the end of your list.\n";
    subtotal = 0;
    int next;
    cin >> next;
    while (next >= 0)
    {
        subtotal = subtotal + next;
        cin >> next;
    }
    cout << "Total egg count for conservationist "
         << "number " << count << " is "
         << subtotal << endl;
    grand_total = grand_total + subtotal;
}
cout << endl << "Total egg count for all reports = "
     << grand_total << endl;
return 0;
}
```

## SELF-TEST EXERCISES

- 36. Write a loop that will write the word Hello to the screen ten times (when embedded in a complete program).

- 37. Write a loop that will read in a list of even numbers (such as 2, 24, 8, 6) and compute the total of the numbers on the list. The list is ended with a sentinel value. Among other things, you must decide what would be a good sentinel value to use.

## 38. Predict the output of the following nested loops:

```
int n, m;
for (n = 1; n <= 10; n++)
   for (m = 10; m > 1; m--)
      cout << n << " times " << m
           << " = " << n * m << endl;
```

## Debugging Loops

No matter how carefully a program is designed, mistakes will still sometimes occur. In the case of loops, there is a pattern to the kinds of mistakes programmers most often make. Most loop errors involve the first or last iteration of the loop. If you find that your loop does not perform as expected, check to see if the loop is iterated one too many or one too few times. Loops that iterate one too many or one too few times are said to have an off-by-one error; these errors are among the most common loop bugs. Be sure you are not confusing less-than with less-than-or-equal-to. Be sure you have initialized the loop correctly. Remember that a loop may sometimes need to be iterated zero times and check that your loop handles that possibility correctly.

Infinite loops usually result from a mistake in the Boolean expression that controls the stopping of the loop. Check to see that you have not reversed an inequality, confusing less-than with greater-than. Another common source of infinite loops is terminating a loop with a test for equality, rather than something involving greater-than or less-than. With values of type double, testing for equality does not give meaningful answers, since the quantities being compared are only approximate values. Even for values of type int, equality can be a dangerous test to use for ending a loop, since there is only one way that it can be satisfied.

First, localize the problem

If you check and recheck your loop and can find no error, but your program still misbehaves, then you will need to do some more sophisticated testing. First, make sure that the mistake is indeed in the loop. Just because the program is performing incorrectly does not mean the bug is where you think it is. If your program is divided into functions, it should be easy to determine the approximate location of the bug or bugs.

Once you have decided that the bug is in a particular loop, you should watch the loop change the value of variables while the program is running. This way you can see what the loop is doing and thus see what it is doing wrong. Watching the value of a variable change while the program is running is called tracing the variable. Many systems have debugging utilities that allow you to easily trace variables without making any changes to your program. If your system has such a debugging utility, it would be well worth your effort to learn how to use it. If your system does not have a debugging utility, you can trace a variable by placing a temporary cout statement in the loop body; that way the value of the variable will be written to the screen on each loop iteration.
