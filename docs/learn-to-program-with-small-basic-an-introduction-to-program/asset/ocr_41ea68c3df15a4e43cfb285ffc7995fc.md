This line of code adds five to the first score at index 1. If you displayed the value of score now, you’d see that score[1] = 85. You could use the next statement to multiply the two elements at indices 1 and 2:

```
score[1] = score[1] * score[2]
```

If score[1] is 80 and score[2] is 85, they are multiplied to get 6,800, which is saved back into score[1]. High score!

# Initializing Arrays

You can access indexed arrays using an integer index. The power of indexed arrays is that you can access their elements using a loop. In this section, we’ll show you how to initialize indexed arrays, display them, and perform some common operations on them, such as finding their maximum element, their sum, their average, and so on.

Let’s say you want to create an array that holds four scores (not the Abe Lincoln type). Here’s the common way to do this:

```
score[1] = 80
score[2] = 85
score[3] = 90
score[4] = 95
```

You can also use a string initializer to set the four values in just one line like this:

```
score = "1=80;2=85;3=90;4=95";
```

This string initializer has four tokens (or fields), which are separated by semicolons. Each token is in this form (and no, you can’t exchange these tokens for prizes):

```
index=value;
```

In this example, the first token is 1=80; the second is 2=85; the third is 3=90; and the fourth is 4=95. The number before the equal sign is the element’s index, and the value after the equal sign is the value stored in that element. Note that there are no spaces before or after the equal sign. Figure 15-2 shows you how this string initializer works.

![](bbox=[0.22, 0.79, 0.75, 0.9])

Figure 15-2: The syntax of an array’s string initializer