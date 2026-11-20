```
cout << endl;
```

In (a), the `while` loop produces nothing, the statement never executes. In (b), the `do...while` loop outputs the number 11 and also changes the value of `i` to 16. This is expected because in a `do...while`, the statement must *always* execute at least once.

A `do...while` loop can be used for input validation. Suppose that a program prompts a user to enter a test score, which must be greater than or equal to 0 and less than or equal to 50. If the user enters a score less than 0 or greater than 50, the user should be prompted to re-enter the score. The following `do...while` loop can be used to accomplish this objective:

```
int score;

do
{
    cout << "Enter a score between 0 and 50: ";
    cin >> score;
    cout << endl;
}
while (score < 0 || score > 50);
```

# **EXAMPLE 5-20**

# # Divisibility Test by 3 and 9

Suppose that $m$ and $n$ are integers and $m$ is nonzero. Then $m$ is called a **divisor** of $n$ if $n = mI$ for some integer $I$; that is, when $m$ divides $n$, the remainder is 0.

Let $n = a_d 10^d + a_{d-1} 10^{d-1} + \dots + a_0$ be an integer. Let $s = a_d + a_{d-1} + \dots + a_1 + a_0$ be the sum of the digits of $n$. It is known that $n$ is divisible by 3 and 9 if $s$ is divisible by 3 and 9. In other words, an integer is divisible by 3 and 9 if and only if the sum of its digits is divisible by 3 and 9.

For example, suppose $n = 27193257$. Then $s = 2 + 7 + 1 + 9 + 3 + 2 + 5 + 7 = 36$. Because 36 is divisible by both 3 and 9, it follows that 27193257 is divisible by both 3 and 9.

Next, we write a program that determines whether a positive integer is divisible by 3 and 9 by first finding the sum of its digits and then checking whether the sum is divisible by 3 and 9.

To find the sum of the digits of a positive integer, we need to extract each digit of the number. Consider the number 951372. Note that $951372 \, \% \, 10 = 2$, which is the last digit of 951372. Also note that $951372 / 10 = 95137$; that is, when the number is divided by 10, it removes the last digit. Next, we repeat this process on the number 95137. Of course, we need to add the extracted digits.