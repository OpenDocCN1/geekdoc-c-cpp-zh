```
setcolor(color);
setfillstyle(HATCH_FILL, color);
fillellipse(x, y, radius, radius);
x = x + radius;
getch(); /* pause for user entry */
}
```

+   2. Experiment with the animation program by removing the call to clearviewport. What happens? Also what happens if you eliminate double buffering by removing the call to swapbuffers? How does changing the value of PAUSE affect the animation?

# Programming

+   1. Write a program that draws an archery target with alternating black and white circles.

+   2. Modify the program in Self-Check Exercise 1 so the ball moves continuously back and forth in a horizontal direction.

# 5.12 Common Programming Errors

Beginners sometimes confuse if and while statements because both statements contain a parenthesized condition. Always use an if statement to implement a decision step and a while or for statement to implement a loop.

The syntax of the for statement header is repeated.

```
for (initialization expression;
     loop repetition condition;
     update expression)
```

Remember to end the initialization expression and the loop repetition condition with semicolons. Be careful not to put a semicolon before or after the closing parenthesis of the for statement header. A semicolon after this parenthesis would have the effect of ending the for statement without making execution of the loop body dependent on its condition.

Another common mistake in using while and for statements is to forget that the structure assumes that the loop body is a single statement. Remember to use braces around a loop body consisting of multiple statements. Some C programmers always use braces around a loop body, whether it contains one or many statements. Keep in mind that your compiler ignores indentation, so the loop below (without braces around the loop body)

```
while (x > xbig)
     x = 2;
     +xbig;
/* intended end of while loop */
```