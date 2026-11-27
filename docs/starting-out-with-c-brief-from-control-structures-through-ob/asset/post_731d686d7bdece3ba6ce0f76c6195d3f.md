
As before, we initialize the variable with 0 because we do not yet know whether a high score has been achieved. After the average score is calculated, we can use the following code to determine whether it is greater than 95. If it is, the highScore variable is set to a nonzero value.

```
if (average > 95)
    highScore = 1; // A nonzero value means true.
```

Later in the program we might use code similar to the following to test the highScore variable, in order to determine whether a high score has been achieved.

```
if (highScore)
    cout << "Congratulations! That's a high score!";
```

You will find flag variables useful in many circumstances, and we will come back to them in future chapters.

> NOTE: Variables that are created inside a function, like main, are not automatically initialized. If you need a variable to start with a particular value, you should initialize it to that value.

## 4.4 Expanding the if Statement

CONCEPT: The if statement can conditionally execute a block of statements enclosed in braces.

What if you want an if statement to conditionally execute a group of statements, not just one line? For instance, what if the test averaging program needed to use several cout statements when a high score was reached? The answer is to enclose all of the conditionally executed statements inside a set of braces. Here is the format:

```
if (expression)
{
    statement;
    statement;
    // Place as many statements here as necessary.
}
```

Program 4-6, another modification of the test-averaging program, demonstrates this type of if statement.

### Program 4-6

```
1 // This program averages 3 test scores.
2 // It demonstrates an if statement executing
3 // a block of statements.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
```

### Program 4-6 (continued)

```
int main()
{
   int score1, score2, score3; // To hold three test scores
   double average; // To hold the average score

   // Get the three test scores.
   cout << "Enter 3 test scores and I will average them: ";
   cin >> score1 >> score2 >> score3;

   // Calculate and display the average score.
   average = (score1 + score2 + score3) / 3.0;
   cout << fixed << showpoint << setprecision(1);
   cout << "Your average is " << average << endl;

   // If the average is greater than 95, congratulate the user.
   if (average > 95)
   {
      cout << "Congratulations!\n";
      cout << "That's a high score.\n";
      cout << "You deserve a pat on the back!\n";
   }
   return 0;
}
```

### Program Output with Example Input Shown in Bold

```
Enter 3 test scores and I will average them: 100 100 100 [Enter]
Your average is 100.0
Congratulations!
That's a high score.
You deserve a pat on the back!
```

### Program Output with Different Example Input Shown in Bold

```
Enter 3 test scores and I will average them: 80 90 70 [Enter]
Your average is 80.0
```

Program 4-6 prints a more elaborate message when the average score is greater than 95. The if statement was expanded to execute three cout statements when highScore is set to true. Enclosing a group of statements inside a set of braces creates a block of code. The if statement will execute all the statements in the block, in the order they appear, only when average is greater than 95. Otherwise, the block will be skipped.

Notice all the statements inside the braces are indented. As before, this visually separates the if statement from lines that are not indented, making it more obvious they are part of the if statement.

> NOTE: Anytime your program has a block of code, all the statements inside the braces should be indented.

### Don't Forget the Braces!

If you intend to conditionally execute a block of statements with an if statement, don't forget the braces. Remember, without a set of braces, the if statement only executes the very next statement. Program 4-7 shows the test-averaging program with the braces inadvertently left out of the if statement.

### Program 4-7

```
1 // This program averages 3 test scores. The braces
2 // were inadvertently left out of the if statement.
3
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 int score1, score2, score3; // To hold three test scores
11 double average; // To hold the average score
12
13 // Get the three test scores.
14 cout << "Enter 3 test scores and I will average them: ";
15 cin >> score1 >> score2 >> score3;
16
17 // Calculate and display the average score.
18 average = (score1 + score2 + score3) / 3.0;
19 cout << fixed << showpoint << setprecision(1);
20 cout << "Your average is " << average << endl;
21
22 // ERROR! This if statement is missing its braces!
23 if (average > 95)
24 cout << "Congratulations!\n";
25 cout << "That's a high score.\n";
26 cout << "You deserve a pat on the back!\n";
27
28 return 0;
29 }
```

### Program Output with Example Input Shown in Bold

```
Enter 3 test scores and I will average them: 80 90 70 [Enter]
Your average is 80.0
That's a high score.
You deserve a pat on the back!
```

The cout statements in lines 24 and 25 are always executed, even when average is not greater than 95. Because the braces have been removed, the if statement only controls execution of line 23. This is illustrated in Figure 4-5.

### Figure 4-5

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_200_0.png)

## Checkpoint

4.5 TRUE or FALSE: Both of the following if statements perform the same operation.

if (sales > 10000)
    commissionRate = 0.15;

if (sales > 10000) commissionRate = 0.15;

4.6 TRUE or FALSE: Both of the following if statements perform the same operation.

if (calls == 20)
    rate *= 0.5;

if (calls == 20)
    rate *= 0.5;

4.7 Although the following code segments are syntactically correct, each contains an error. Locate the error.

A) if (hours > 40);
    cout << hours << " hours qualifies for overtime.\n";

B) balance = 1000;
    if (interestRate = .07)
    cout << "This account is earning the maximum rate.\n";

C) if (interestRate > .07)
    cout << "This account earns a $10 bonus.\n";
    balance += 10.0;

4.8 Write an if statement that assigns 0 to x if y is equal to 20.

4.9 Write an if statement that multiplies payRate by 1.5 if hours is greater than 40.

4.10 Write an if statement that assigns .20 to commission if sales is greater than or equal to 10000.00.

4.11 Write an if statement that sets the variable fees to 50 if the flag variable max is set to true.

## 4.5 The if/else Statement

CONCEPT: The if/else statement will execute one group of statements if the expression is true, or another group of statements if the expression is false.

The if/else statement is an expansion of the if statement. Here is its format:

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_202_0.png)

```
if (expression)
   statement or block
else
   statement or block
```

As with the if statement, an expression is evaluated. If the expression is true, a statement or block of statements is executed. If the expression is false, however, a separate group of statements is executed. Program 4-8 uses the if/else statement along with the modulus operator to determine if a number is odd or even.

### Program 4-8

```
1 // This program uses the modulus operator to determine
2 // if a number is odd or even. If the number is evenly divisible
3 // by 2, it is an even number. A remainder indicates it is odd.
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9    int number;
10
11    cout << "Enter an integer and I will tell you if it\n";
12    cout << "is odd or even. ";
13    cin >> number;
14    if (number % 2 == 0)
15       cout << number << " is even.\n";
16    else
17       cout << number << " is odd.\n";
18    return 0;
19 }
```

### Program Output with Example Input Shown in Bold

Enter an integer and I will tell you if it
is odd or even. 17 [Enter]
17 is odd.

The else part at the end of the if statement specifies a statement that is to be executed when the expression is false. When number % 2 does not equal 0, a message is printed indicating the number is odd. Note that the program will only take one of the two paths in the if/else statement. If you think of the statements in a computer program as steps taken
