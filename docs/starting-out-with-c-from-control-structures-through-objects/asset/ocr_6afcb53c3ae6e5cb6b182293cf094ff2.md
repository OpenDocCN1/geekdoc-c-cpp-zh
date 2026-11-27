statements when a high score was reached? The answer is to enclose all of the conditionally executed statements inside a set of braces. Here is the format:

```
if (expression)
{
   statement;
   statement;
   // Place as many statements here as necessary.
}
```

Program 4-6, another modification of the test-averaging program, demonstrates this type of if statement.

# Program 4-6

```
1 // This program averages 3 test scores.
2 // It demonstrates an if statement executing
3 // a block of statements.
4 #include <iostream>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 const int HIGH_SCORE = 95; // A high score is 95 or greater
11 int score1, score2, score3; // To hold three test scores
12 double average; // To hold the average score
13
14 // Get the three test scores.
15 cout << "Enter 3 test scores and I will average them ";
16 cin >> score1 >> score2 >> score3;
17
18 // Calculate and display the average score.
19 average = (score1 + score2 + score3) / 3.0;
20 cout << fixed << showpoint << setprecision(1);
21 cout << "Your average is " << average << endl;
22
23 // If the average is high, congratulate the user.
24 if (average > HIGH_SCORE)
25 {
26 cout << "Congratulations!\n";
27 cout << "That's a high score.\n";
28 cout << "You deserve a pat on the back!\n";
29 }
30
31 return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter 3 test scores and I will average them 100 100 100 [Enter]
Your average is 100.0
Congratulations!
That's a high score.
You deserve a pat on the back!
(program output continues)