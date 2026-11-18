
and at the end of each execution 1 is added to i (the change statement). The practical result of this is that in this case the loop will execute 10 times as i moves from 0 to 9 inclusive. It is usual to start loops that count in this way with an initial value of 0.

The statements controlled by the loop are enclosed in the usual curly brackets:

```
for (<initialisation statement>; <continuation condition>; <change statement>) {
 // statements
}
```

As usual the statements are indented to emphasise the fact that they are inside the loop. Any Java statements may appear inside the loop, including conditional statements and other loops.

The variable declared in the initialisation is called the loop's control variable. It can be of any data type but it is most usually an integer. It does not necessarily have to be declared inside the first line of the loop, but it most usually is.

The control variable is often used inside the loop. For example, to print the first 10 integers (starting at 0, of course) the loop would be:

```
for (int i = 0; i < 10; i++) {
 System.out.println (i);
}
```

A slightly more useful loop prints out the 12 times table:

```
for (int i = 1; i < 13; i++) {
 System.out.print (i);
 System.out.print (" x 12 = ");
 System.out.println (i * 12);
}
```

This loop generates a lot of output for a small amount of code. This is the power of loops. This program might also remind you of Buddy's "Times Table" program from Chapter 9; we'll look at that how program can be rewritten with a loop later on.

While the control variable can be used in any statement inside the loop there are two important rules:

- 1. The control variable should never be altered inside the loop. It should be altered only when an execution of the statements inside the loop has ended.
- 2. If the control variable is declared in the header of the loop it cannot be used once the loop has terminated.

If it is necessary to use the value of the control variable after the loop has finished it can be declared before the loop:

```
int i;
for (i = 0; i < 10; i++) {
 System.out.println (i);
}
// i can be used here
```

Otherwise, attempting to use the control variable after the loop has finished will result in an error:

```
for (int i = 0; i < 10; i++) {
    System.out.println(i);
}
```

`// using i here is an error`

By far the most common use of a for loop is just to execute a set of statements a given number of times; the easiest way of doing this is always to count up to this number. This gives a loop of a general form that will cause statements to be executed n times:

```
for (int i = 0; i < n; i++) {
    // statements executed n times
}
```

Other less common possibilities include printing out just even numbers:

```
for (int e = 0; e < 10; e += 2) {
    System.out.println(e);
}
```

or counting backwards from a number:

```
for (int b = 10; b > 0; b--) {
    System.out.println(b);
}
```

You might want to type these loops into small programs to see what they do.

for loops are called determinate loops because the number of times that the loop will be executed can always be predicted (hence determined) before the loop begins. This does not mean that the number of times a certain loop executes is always the same; the number is often controlled by, or based on, the values of other variables in the program.

For example the loop to print the 12 times table:

```
for (int i = 1; i <= 12; i++) {
    System.out.print(i);
    System.out.print(" x 12 = ");
    System.out.println(i * 12);
}
```

might be more useful if the user could choose how many terms of the table to see:

```
int terms;
/* get the number of terms - in reality this number
would also be validated with a conditional statement */
System.out.print("Enter the number of terms: ");
terms = Console.readInt();
// display the table
for (int i = 0; i < terms; i++) {
    System.out.print(i);
    System.out.print(" x 12 = ");
    System.out.println(i * 12);
}
```

It is not possible to forecast how many times this loop will be executed before the program is run, but the number will always be known immediately before the loop starts.

The loop could easily be extended to allow the user to pick the first value in addition to the number of terms:

```
int start;
int terms;
System.out.print ("Enter the first value: ");
start = Console.readInt ();
System.out.print ("Enter the number of terms: ");
terms = Console.readInt ();
/* these values should be validated here, and the
loop executed only if they are sensible! */
for (int i = start; i<= start + terms; i++) {
    System.out.print (i);
    System.out.print (" * 12 = ");
    System.out.println (i * 12);
}
```

Finally, some specialised users might require only alternate terms in the table:

```
for (int i = start; i<= start + terms; i+=2) {
    System.out.print (i);
    System.out.print (" * 12 = ");
    System.out.println (i * 12);
}
```

for loops are used when the number of times that a loop will be executed can be determined for certain before the loop is executed for the first time. If this number cannot be determined then the alternative, an indeterminate loop, must be used instead.

## while loops

A while loop is indeterminate; this means that it causes statements to be executed while some Boolean condition is true. The condition can be anything that produces a Boolean value, much like the condition of an if statement. A while loop is started with a line of the form:

while (<condition>)

and the program statement or statements affected by the loop appear immediately below enclosed with the familiar braces:

```
while (<condition>) {
    // statements
}
```

The statements are of course indented to make it clear that they are inside the loop. As with a for loop, any valid statements may appear inside the loop, including other loops.

The statements will continue to be executed as long as the condition in the loop is true. When the final statement in the sequence is reached control returns to the first, and so on. This means that:

- the condition must at some point become false or the loop will never terminate;
- if the condition is not true the first time the loop is to be executed the statements will never be executed at all;
- the programmer must be confident of the value of the condition every time the loop is reached, including the first.

while loops are often used to make sure that the values entered by users are as expected. If the user enters an invalid value a while loop can be used to provide an error message and repeat the prompt until an acceptable value is provided:

```
int aNumber;
System.out.print ( "Enter a number between 1 and 10: " );
aNumber = Console.readInt ( );
while ( aNumber < 1 || aNumber > 10 ) {
System.out.println ( "Error: number out of range" );
System.out.print ( "Enter a number between 1 and 10: " );
aNumber = Console.readInt ( );
}
```

### The condition

aNumber < 1 || aNumber > 10

defines the state when the number entered is out of the required range and therefore invalid. The loop is executed only if the first attempt to enter the number is invalid and it will repeat until a valid number is entered:

```
Enter a number between 1 and 10: 15
Error: Number out of range
Enter a number between 1 and 10: 20
Error: Number out of range
Enter a number between 1 and 10: 7
```

This produces a much neater dialogue between the user and the program. If the user makes a mistake they have the chance to correct the error immediately rather than having to run the whole program again.

Care must be taken that the value of the condition changes at some point in the loop. For example, this loop will never terminate:

```
int aNumber = 10;
while ( aNumber > 10 ) {
System.out.print ( "The number is " + aNumber );
aNumber++;
}
```

Here the value of aNumber will keep increasing and the value of the Boolean expression controlling the loop (that aNumber must be greater than or equal to 10) will always be true. The loop is an infinite loop. In some very unusual situations an infinite loop is what is required, but such situations are very rare. If you find yourself with a program that never seems to end, it’s always a good idea to check for infinite loops.

Sometimes the statements inside a while loop will not be executed at all. If the condition is initially false, then control skips past the loop and the statements are never executed. There are times, however, when it is clear beforehand that the statements inside the loop will always need to be executed at least once. In this case there is an alternative form of indeterminate loop that can handle this situation more elegantly.
