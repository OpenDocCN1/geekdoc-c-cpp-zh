
factorial = factorial * count;

The expression 1 * 2 evaluates to 2. Thus, 2 is stored as the new value of factorial.

```
factorial = factorial * count;
```

Next, the value of count increases to 3. Thus, the expression on the right-hand side is 2 * 3.

```
factorial = factorial * count;
```

The expression 2 * 3 evaluates to 6. Thus, 6 is stored as the new value of factorial.

```
factorial = factorial * count;
```

Next, the value of count increases to 4. Thus, the expression on the right-hand side is 6 * 4.

```
factorial = factorial * count;
```

The expression 6 * 4 evaluates to 24. Thus, 24 is stored as the new value of factorial.

```
factorial = factorial * count;
```

Next, the value of count increases to 5. Thus, the expression on the right-hand side is 24 * 5.

```
factorial = factorial * count;
```

The expression 24 * 5 evaluates to 120. Thus, 120 is stored as the new value of factorial.

```
factorial = factorial * count;
```

Next, the value of count increases to 6. Our loop condition is now false, so the looping stops. The performance of the for statement is complete.

Notice that each time the body of the for statement is performed, the resulting value of factorial is indeed equal to the factorial of the current value of count. Thus, when the loop stopped, the final value of factorial was equal to the factorial of 5.

```
factorial = (factorial * count);
```

| 5! | = | 120 |
|---|---|---|
| count | factorial | |
| 5 | 120 | |

We can display each of these calculated factorials by adding the following call to the println() function inside the body of our loop:

```
int integer;
integer = 5;

int factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    factorial = factorial * count;
    println(count + "! = " + factorial);
}
```

Also, after the for statement, let's add another call to the println() function to display the final result:

```
int integer;
integer = 5;

int factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    factorial = factorial * count;
    println(count + "! = " + factorial);
}

println("Answer: " + integer + "! is " + factorial);
```

When we run this program, we now see the following output to the console:

```
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120

Answer: 5! is 120
```

This output is correct. And if we change the initial value of integer to 6,

```
integer = 6;
```

then when we run our program, we see the following output:

```
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
6! = 720
Answer: 6! is 720
```

This output is also correct. Now, let's change our initial value of the integer variable to 1:

```
integer = 1;
```

Now, when we run the program, we see the following output in the console:

```
1! = 1
Answer: 1! is 1
```

This output is also correct. Finally, let's change our initial value of the integer variable to 0:

```
integer = 0;
```

Now, when we run the program, we see only the following output to the console:

```
Answer: 0! is 1
```

This result is correct because according to the mathematical definition of a factorial, 0! is equal to 1. However, look closely at the console output. The statements in the body of the for statement were not executed, not even once. This is because when the value of integer is 0, the condition in the heading of the for loop is already false:

![](img/d1536b76dc9068b304a24b0563beff53_369_0.png)

```
for (int count = 1; count <= integer; count = count + 1)
{
   factorial = factorial * count;
   println(count + "! = " + factorial);
}
```

Thus, in this case, the entire body of the for statement is skipped. However, because we initialized the value of the factorial variable to 1, we still obtain the correct result when the answer is displayed by the last statement in our program.

Factorials grow large very quickly! We can go up to 16 as the value of our number before we overflow the capacity of the int variable type and negative integers begin to be displayed in the console. Processing also provides the long primitive data type for storing larger integers. If we change the declaration of the factorial variable to type long as follows, then we can calculate up to the factorial of 20 before overflow occurs:

```
int integer;
integer = 5;

long factorial;
factorial = 1;

for (int count = 1; count <= integer; count = count + 1)
{
    factorial = factorial * count;
    println(count + "! = " + factorial);
}

println("Answer: " + integer + "! is " + factorial);
```

Now, when we run this program, we get the following output to the console:

```
1! = 1

...

20! = 2432902008176640000
Answer: 20! is 2432902008176640000
```

Save and close the Factorial program.

## Nested for Loops

It is possible to nest one for statement inside another for statement. These are known as nested for statements.

Nested for loops will not be used often in this text, so it's alright if you don't understand everything that is introduced in the following examples. Still, it's good to have a general idea of the kind of effect that nested for statements can produce, and these examples are intended to help give this to you.

Select File > New to start a new program. Save this program as NestedSeats.

![](img/d1536b76dc9068b304a24b0563beff53_371_0.png)

As an illustration of the basic logic of two nested for statements, let's consider an example. Suppose there is a classroom with four rows, numbered 1-4. In each row, there are six seats, numbered 1-6.

| | seat | seat | seat | seat | seat | seat |
|---|---|---|---|---|---|---|
| row 1 | 1 | 2 | 3 | 4 | 5 | 6 |
| row 2 | 1 | 2 | 3 | 4 | 5 | 6 |
| row 3 | 1 | 2 | 3 | 4 | 5 | 6 |
| row 4 | 1 | 2 | 3 | 4 | 5 | 6 |

Now, suppose we want to write a for statement to count through and display the seat numbers that appear in any row. In order to accomplish this, we can write

```
for (int seat = 1; seat <= 6; seat = seat + 1)
{
    print( "Seat " + seat );
}
```

Let's also add a call to the println() function to identify the end of the row:

```
for (int seat = 1; seat <= 6; seat = seat + 1)
{
    print( "Seat " + seat );
}
println( "-- end of row");
```

When we run this program, we see the following output in the console:

```
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
```

Now, suppose we would instead like to have a for statement to count through and display the row numbers. For this, we can write

```
for (int row = 1; row <= 5; row = row + 1)
{
    println("Row: " + row );
}
```

When we run this program, we now see the following output to the console:

```
Row: 1
Row: 2
Row: 3
Row: 4
Row: 5
```

Now, suppose we wish to count through all the seats, row by row. The order of this counting would be

![](img/d1536b76dc9068b304a24b0563beff53_372_0.png)

To achieve this order of counting in our program, let's try putting the code for the seat-counting for statement inside the row-counting for statement:

```
for (int row = 1; row <= 5; row = row + 1)
{
    println("Row: " + row);
    for (int seat = 1; seat <= 6; seat = seat + 1)
    {
        print(" Seat " + seat);
    }
    println(" -- end of row");
}
```

Now, when we run this program, we see the following output to the console:

```
Row: 1
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 2
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 3
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 4
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
Row: 5
Seat 1 Seat 2 Seat 3 Seat 4 Seat 5 Seat 6 -- end of row
```

As you can see, these nested for statements have the effect of counting through each of the seats in the classroom, row by row. By nesting one for statement inside the other, the inner for loop performs its entire range of counting through the seats each time the outer for loop advances one row ahead in its program. Save and close the NestedSeats program.

## Nested for Statements and Pixels: A Graphical Example

Nested for statements are somewhat complicated. However, they can also enable us to produce some interesting graphical effects in Processing. For example, nested for statements can be very useful when there is some operation that we would like to perform throughout the canvas. To illustrate this, we can manipulate the entire canvas, pixel by pixel, using two nested for statements. Select File > New to start a new program. Save this program as NestedPixels.

![](img/d1536b76dc9068b304a24b0563beff53_373_0.png)

We'll use a 300-pixel by 200-pixel canvas:

```
size(300, 200);
```

We can count through each pixel in the canvas in the same way that we did with our classroom seat example. The following for statement will count through each pixel column of the canvas:

```
for (int column = 0; column < width; column = column + 1)
{
}
```

![](img/d1536b76dc9068b304a24b0563beff53_373_1.png)
