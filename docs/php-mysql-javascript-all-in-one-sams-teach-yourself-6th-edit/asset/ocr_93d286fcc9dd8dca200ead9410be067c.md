Each of the examples in Table 12.3 transforms the value of $x using the value of the right-side operand. Subsequent uses of $x will refer to the new value. Here’s an example:

```
$x = 4;
$x += 4; // $x now equals 8
$x += 4; // $x now equals 12
$x -= 3; // $x now equals 9
```

These operators are used throughout the scripts in the book. You will frequently see the combined concatenation assignment operator when you begin to create dynamic text. Looping through a script and adding content to a string, such as dynamically building the HTML markup to represent a table, is a prime example of the use of a combined assignment operator.

# Automatically Incrementing and Decrementing an Integer Variable

When coding in PHP, you will often find it necessary to increment or decrement a variable that is an integer type. You usually need to do this when you are counting the iterations of a loop. You have already learned two ways of doing this. You can increment the value of $x using the addition operator, like so:

```
$x = $x + 1; // $x is incremented by 1
```

Or you can use a combined assignment operator, like this:

```
$x += 1; // $x is incremented by 1
```

In both cases, the new value is assigned to $x. Because expressions of this kind are common, PHP provides some special operators that allow you to add or subtract the integer constant 1 from an integer variable, assigning the result to the variable itself. These are known as the post-increment and post-decrement operators. The post-increment operator consists of two plus symbols appended to a variable name:

```
$x++; // $x is incremented by 1
```

This expression increments the value represented by the variable $x by 1. Using two minus symbols in the same way decrements the variable:

```
$x--; // $x is decremented by 1
```

If you use the post-increment or post-decrement operators in conjunction with a conditional operator, the operand is modified only after the first operation has finished:

```
$x = 3;
$y = $x++ + 3;
```

In this instance, $y first becomes 6 (the result of 3 + 3) and then $x is incremented.