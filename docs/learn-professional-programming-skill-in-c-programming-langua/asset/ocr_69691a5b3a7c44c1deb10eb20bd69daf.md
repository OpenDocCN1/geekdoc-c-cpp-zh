The third argument or part of the loop Counter Expression is also called counter argument of the loop, it increments or decrements the loop index variable by a specified any step value and counts the number of iterations or executions of the loop. As a counted loop “while loop” has the following general syntax in C++ programming language:

```
Variable = Start_Expression;
while (Test_Expression)
{
...............
Body of the loop
...............
Variable += Count_Expression;
}
```

In the above syntax Variable is the loop index variable, the Start_Expression is the first part of the loop that specifies the initial value of the loop index variable. The Test_Expression is the second part of the loop that specifies the final value of the loop index variable or condition of the loop. The Counter_Expression is the third part of the loop that increments or decrements the loop index variable by a specified any step value and counts the number of iterations or executions of the loop. Following are the programming examples of the while loop used as counted loop:

# Program # 15

| Write a program that displays the first 10 natural numbers using while loop. |
|---|
| #include<iostream> |
| #include<conio.h> |
| using namespace std; |
| int main() |
| { |
| int x; |
| x = 1; |
| while(x <= 10) |