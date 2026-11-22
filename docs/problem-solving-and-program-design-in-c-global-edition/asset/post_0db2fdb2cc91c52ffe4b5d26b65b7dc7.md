
- **single buffering** the default case in which only one memory area is allocated
- **buffer** an area of memory where data to be displayed or printed is temporarily stored
- **double buffering** a technique used in graphics programming to reduce display flicker; the second buffer is filled while the contents of the first buffer is displayed and then the roles of the buffers are reversed

Animation programs use a technique called double buffering to reduce the screen flicker and make the motion seem smoother. In single buffering (the default situation), a single memory area (or buffer) is used to hold the frame that will be shown next on the screen. After the buffer is filled, its bytes are sent to the graphics hardware for display. When done, the bytes for the next frame are loaded into the buffer. In double buffering, while the bytes in the first buffer are being sent to the graphics display, the second buffer is being filled with the bytes for the next frame. Then, the contents of the second buffer are sent to the graphics hardware, while the first buffer is being filled. The extra buffer enables the screen display to be refreshed more frequently, resulting in less flicker between transitions. In graphics.h, double buffering is turned on by setting the sixth argument for initwindow to TRUE.

```
initwindow(width, height,
"Pong – close window to quit", 0, 0, TRUE);
```

Because the while loop condition is TRUE, the loop executes “forever,” or until the user closes the window. The loop begins by clearing the window for the new frame (function clearviewport). Next, it draws the ball in the new frame (stored in the second buffer). Then the buffers are swapped (function swapbuffers) and there is a delay of 10 milliseconds while the ball is displayed in its new position.

```
swapbuffers();
delay(PAUSE);
```

The if statements change the direction of motion when the ball reaches an edge. For example, in the statement below, the first condition is true if the current x position is closer to the left edge than the radius of the ball. In that case, the ball should move to the right (stepx is positive).

```
if (x <= RADIUS)    /* Is ball too close to left edge? */
    stepx = DELTA;    /* Move right */
else if (x >= width - RADIUS) /* Is ball too close to right edge? */
    stepx = -DELTA;   /* Move left */
```

The second condition is true if the x position of the ball is too close to the right edge, so the ball should move to the left (stepx is negative). The assignment statements at the end of the loop compute the position of the ball for the next frame.

Figure 5.24 shows a trace of the ball as it bounces around the screen. This was obtained by removing the call to clearviewport. In the actual display, only one ball would be drawn at a time. Table 5.7 shows the new graphics functions introduced in this section.

## FIGURE 5.24
Trace of the Moving Ball

![](img/e2e5ec857f54673e4aa2136a3f11f564_317_0.png)

## EXERCISES FOR SECTION 5.11

### Self-Check

- 1. What would be drawn by the following fragment?

```
radius = 20;
x = radius;
y = getmaxy() / 2;
for (int i = 1; i <= 10; ++i)
{
    color = i & 16;
}
```

### TABLE 5.7 Functions in Graphics Library

| Function Prototype | Effect |
| :--- | :--- |
| void clearviewport() | Clears the active viewport. The current window is the default viewport. |
| void delay(int) | The program pauses for the number of milliseconds specified by its argument. |
| swapbuffers() | Swaps the buffers if double buffering is turned on. |

```
setcolor(color);
setfillstyle(HATCH_FILL, color);
fillellipse(x, y, radius, radius);
x = x + radius;
getch(); /* pause for user entry */
}
```

- 2. Experiment with the animation program by removing the call to clearviewport. What happens? Also what happens if you eliminate double buffering by removing the call to swapbuffers? How does changing the value of PAUSE affect the animation?

### Programming

- 1. Write a program that draws an archery target with alternating black and white circles.
- 2. Modify the program in Self-Check Exercise 1 so the ball moves continuously back and forth in a horizontal direction.

## 5.12 Common Programming Errors

Beginners sometimes confuse if and while statements because both statements contain a parenthesized condition. Always use an if statement to implement a decision step and a while or for statement to implement a loop.

The syntax of the for statement header is repeated.

```
for (initialization expression;
    loop repetition condition;
    update expression )
```

Remember to end the initialization expression and the loop repetition condition with semicolons. Be careful not to put a semicolon before or after the closing parenthesis of the for statement header. A semicolon after this parenthesis would have the effect of ending the for statement without making execution of the loop body dependent on its condition.

Another common mistake in using while and for statements is to forget that the structure assumes that the loop body is a single statement. Remember to use braces around a loop body consisting of multiple statements. Some C programmers always use braces around a loop body, whether it contains one or many statements. Keep in mind that your compiler ignores indentation, so the loop below (without braces around the loop body)

```
while (x > xbig)
    x = 2;
    xbig++;
/* intended end of while loop */
```

really executes as

```
while (x > xbig)
    x = 2; /* only this statement is repeated */
xbig++;
```

The C compiler can easily detect that there is something wrong with a program fragment in which a closing brace has been omitted in a compound statement. However, the error message noting the symbol's absence may be far from the spot where the brace belongs, and other error messages often appear as a side effect of the omission. When compound statements are nested, the compiler will associate the first closing brace encountered with the innermost structure. Even if it is the terminator for this inner structure that is left out, the compiler may complain about the outer structure. In the example that follows, the body of the `while` statement is missing a brace. However, the compiler will associate the closing brace before `else` with the body of the while loop and then proceed to mark the `else` as improper.

```
printf("Experiment successful? (Y/N) ");
scanf("%c", &ans);
if (ans == 'Y') {
    printf("Enter one number per line (Enter %d to quit)\n ",
    SENT);
    scanf("%d", &data);
    while (data != SENT) {
        sum += data;
        printf("> ");
        scanf("%d", &data);
    } /* <-- missing } */
} else {
    printf("Try it again tomorrow.\n");
    printf("Now follow correct shutdown procedure.\n");
}
```

Be careful when you use tests for inequality to control the repetition of a loop. The following loop is intended to process all transactions for a bank account while the balance is positive:

```
scanf("%d%lf", &code, &amount);
while (balance != 0.0) {
    ...
    scanf("%d%lf", &code, &amount);
}
```

If the bank balance goes from a positive to a negative amount without being exactly 0.0, the loop will not terminate (an infinite loop). This loop is safer:

```
scanf("%d%lf", &code, &amount);
while (balance > 0.0) {
    ...
    scanf("%d%lf", &code, &amount);
}
```

Be sure to verify that a loop's repetition condition will eventually become false (0); otherwise, an infinite loop may result. If you use a sentinel-controlled loop, remember to provide a prompt that tells the program's user what value to enter as the sentinel. Make sure that the sentinel value cannot be confused with a normal data item.

One common cause of a nonterminating loop is the use of a loop repetition condition in which an equality test is mistyped as an assignment operation. Consider the following loop that expects the user to type the number 0 (actually any integer other than 1) to exit:

```
do {
    . . .
    printf("One more time? (1 to continue/0 to quit) > ");
    scanf("%d", &again);
} while (again = 1); /* should be: again == 1 */
```

The value of the loop repetition condition will always be 1, never 0 (false), so this loop will not exit on entry of zero or any other number.

A do-while always executes at least once. Use a do-while only when there is no possibility of zero loop iterations. If you find yourself adding an if statement to patch your code with a result like this

```
if (condition1)
    do {
        . . .
    } while (condition1);
```

replace the segment with a while or for statement. Both these statements automatically test the loop repetition condition before executing the loop body.

Do not use increment, decrement, or complex assignment operators as sub-expressions in complex expressions. At best, such usage leads to expressions that are difficult to read; at worst, to expressions that produce varying results in different implementations of C.

Remember the parentheses that are assumed to be around any expression that is the second operand of a compound assignment operator. Since the statement

```
a *= b + c;
is equivalent to
a = a * (b + c);
there is no shorter way to write
a = a * b + c;
```

Be sure that the operand of an increment or decrement operator is a variable and that this variable is referenced after executing the increment or decrement operation. Without a subsequent reference, the operator's side effect of changing the value of the variable is pointless. Do not use a variable twice in an expression in which it is incremented/decremented. Applying the increment/decrement operators to constants or expressions is illegal.
