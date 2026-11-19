# infinite loop

![](bbox=[0.31, 0.08, 0.35, 0.11])

Make sure that the loop-continuation-condition eventually becomes false so that the loop will terminate. A common programming error involves infinite loops (i.e., the loop runs forever). If your program takes an unusually long time to run and does not stop, it may have an infinite loop. If you are running the program from the command window, press CTRL+C to stop it.

# off-by-one error

![](bbox=[0.31, 0.2, 0.35, 0.23])

# Caution

Programmers often make the mistake of executing a loop one more or one less time. This is commonly known as the off-by-one error. For example, the following loop displays Welcome to C++ 101 times rather than 100 times. The error lies in the condition, which should be count < 100 rather than count <= 100.

```
int count = 0;
while (count <= 100)
{
    cout << "Welcome to C++!\n";
    count++;
}
```

![](bbox=[0.07, 0.39, 0.13, 0.43])

Repeat subtraction quiz

Recall that Listing 3.4 SubtractionQuiz.cpp gives a program that prompts the user to enter an answer for a question on subtraction. Using a loop, you can rewrite the program to let the user enter a new answer until it is correct, as shown in Listing 5.1.

# LISTING 5.1 RepeatSubtractionQuiz.cpp

```
1 #include <iostream>
2 #include <ctime> // for time function
3 #include <cstdlib> // for rand and srand functions
4 using namespace std;
5
6 int main()
7 {
8 // 1. Generate two random single-digit integers
9 srand(time(0));
10 int number1 = rand() % 10;
11 int number2 = rand() % 10;
12
13 // 2. If number1 < number2, swap number1 with number2
14 if (number1 < number2)
15 {
16 int temp = number1;
17 number1 = number2;
18 number2 = temp;
19 }
20
21 // 3. Prompt the student to answer "what is number1 - number2"
22 cout << "What is " << number1 << " - " << number2 << "? ";
23 int answer;
24 cin >> answer;
25
26 // 4. Repeatedly ask the user the question until it is correct
27 while (number1 - number2 != answer)
28 {
29 cout << "Wrong answer. Try again. What is "
30 << number1 << " - " << number2 << "? ";
31 cin >> answer;
32 }
33 }
```

# include ctime

# include cstdlib

# set a seed

# generate number1

# generate number2

# swap numbers

# enter answer

# check answer

# enter answer