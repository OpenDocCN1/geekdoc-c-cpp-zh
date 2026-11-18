
## do...while loops

do...while loops are a specialised form of while loop. In fact any do...while loop can always be written as a while loop. The only advantage of this type of loop is that the resulting code can be neater. The relationship between these two types of indeterminate loop is not unlike that between the if statement and the switch statement – it is possible to get by with only one, but using both makes for neater programs.

The statements inside a do...while loop are always executed at least once. The loop is once again controlled by a condition but this time condition is tested only after the statements inside the loop have been executed; if the condition is true then the loop is executed once again. The format of the loop makes the location of the test clear:

```
do {
    // statements
} while (<conditions>);
```

As is now very familiar, the statements inside the loop are enclosed with braces and are indented. Also as usual, the statements may include any valid Java statements, including other loops.

do...while loops may also be used to validate values entered by a user. Their use for this is reasonable since the user is always going to have to enter the value at least once and therefore the statements in the loop will always have to be executed at least once.

A do...while loop can be used to validate user input:

```
do {
    System.out.print("Enter a number between 1 and 10: ");
    aNumber = Console.readInt();
    if ((aNumber < 1) || (aNumber > 10)) {
        System.out.print("Error: Number out of range");
    }
} while ((aNumber < 1) || (aNumber > 10));
```

This is obviously very similar to the example using a while loop and there is little to choose between the two. Both include some duplication of code; the while loop example has two System.out.print statements and this version has the condition tested twice. The two are equivalent; the choice of which to use in a particular application would come down to the usual matter of style and taste.

This observation applies to most cases where an indeterminate loop is used. If it is obvious that the loop will always be executed at least once then a do...while loop is the correct choice, but many programs could equally be written with either form of loop.

- And indeed, vice versa.
- It's interesting that I tend to prefer the do...while version but everyone I work with seems to use the while version. It really is just down to style and preference – programming style can be a very personal thing.

## A final warning about == and =

Finally, a word about a very common error. Very often an indeterminate loop executes as long as some variable has a particular value. This is most commonly the value of some Boolean variable:

```
boolean finished = false;
while (finished == false) {
  // statements
}
```

or in general:

```
while (<variable> == <value>) {
  // statements
}
```

A very common error and careless error is to write loops of this form as:

```
while (<variable> = <value>) {
  // statements
}
```

or

```
do {
  // statements
} while (<variable> = <value>);
```

Neither of these loops will behave as expected. If the variable is any type other than boolean the program will fail to compile. The compiler spots that = has been used instead of == and points this out. On the other hand, if a boolean has been used the program will compile correctly, but will then fail to work as expected when run.

The problem is that the = (is assigned) operator has been used instead of the == (equals) operator. If you find that one of your programs has a loop that is not behaving as expected this is always something to check. The correct loops are of course:

```
while (<variable> == <value>) {
  // statements
}
```

and

```
do {
  // statements
} while (<variable> == <value>);
```

The same error can, of course, also crop up in any condition, and particularly in conditional statements. The trick to avoid this is to get into the habit of never writing:

```
finished == true
```

## Flow of control

Armed with loops and conditional statements you can now write programs that have a complex flow of control. While your programs still execute in a general sense from top to bottom you now have much more control over precisely what is going on.

This is a very basic skill of programming, so it’s time to get some practice in with some examples and exercises.

![](img/88ab59a8a914ad6d2054af193af2fe40_228_0.png)

## Example 1 – Buddy’s tables revisited

Buddy is very happy with his “Times Table” program, but the contents of his main method are starting to worry him. There seems to be a lot of repetition, and he is wondering if a loop could make his program neater. The question arises of whether he is correct ...

Buddy’s program calculated the first six terms of a times table; the number of the table required was provided as command line argument. The body of the main method looked like this:

```
TimesTable tt = new TimesTable ();
int num = Integer.parseInt (args[0]);
tt.println (1, num);
tt.println (2, num);
tt.println (3, num);
tt.println (4, num);
tt.println (4, num);
tt.println (5, num);
tt.println (6, num);
```

This is indeed an obvious case where a loop can be used. The first parameter of the `printLine` method is clearly varying from 1 to 6, and this can easily be replaced with the control variable of a suitable loop. The loop is determinate since we know that it will always execute exactly 6 times, so this is a case where a `for` loop is appropriate.

The 6 statements printing the tables are simply replaced with:

```
for (int i = 1; i <= 6; i++) {
    tt.println (i, num);
}
```

This solution is shorter and neater and, as we will see in a moment, is much easier to extend.

## Example 2 – Elvis's harder tables

Elvis is impressed with Buddy's program but wants a program that will do more. He wants a program that will print 13 terms of each table (starting at '0 times' and finishing with '12 times'. He also wants to print out complete versions of the first 13 tables so that he can get some revision in.

He decides to use Buddy's program as the basis for his own. What does he need to change?

Two loops are actually needed in this program. One will count the number of tables and one will count through the terms of the tables. Since both loops are always required to execute exactly 13 times this is a clear case where a `for` loop should be used for both.

There are also two changes needed to Buddy's program. The first will make the program count up to '12 times' rather than the current 6 and the second will make the program repeat for a number of tables. When more than one change is to be made to a program it is always a good idea to make changes to program one at a time. This means that any error that occurs will always have been caused by the most recent change; it should therefore be easier to spot, isolate, and correct.

The first stage is therefore to alter Buddy's program so that 12 terms are printed for each table. With the changes just made, this is trivial as the only change needed is in the loop which becomes:

```
for (int i = 0; i <= 12; i++) {
    tt.println (i, num);
}
```

This could equally well be written like this:

```
for (int i = 0; i <= 12; i++) {
    tt.println (i, num);
}
```

which is the style that many Java programmers (particularly those brought up on C or C++) might prefer; it's just the usual matter of style and preference.

Now we come on to add Elvis's requirement for many tables. Once again we can forecast in advance how many tables will be printed; this is obviously another determinate loop. Another `for` loop is needed.

The code looks a little complicated, but it can be built up gradually. The first step might be to include some neat headings for each table, so this loop would print out some headings for each of the tables:

```
for (int table = 0; table < 13; table++) {
    System.out.print("The ");
    System.out.print(table);
    System.out.println(" Times Table");
}
```

It's worth noting in passing here that there is no need for three separate System.out.println lines here; it's just done like this to keep the lines on the page. The < 13 here is another matter of preference. Since the loop is intended to count up to 12 you might prefer:

```
for (int table = 0; table <= 12; table++)
    tt.println(table);
```

which amounts to exactly the same thing. In this case the control variable has been given a meaningful name; this becomes a very good idea when there is more than one loop in a program as there is here.

We already have a loop to print out a particular times table. In the current program the number of the table required is stored in the variable num which is obtained via a command line argument:

```
for (int i = 0; i < 13; i++) {
    tt.println(i, num);
}
```

The trick in writing Elvis's program to print out a collection of tables is to put the second loop inside the first. As a first step to doing this, this pair of loops will print out the required times table 13 times:

```
for (int table = 0; table < 13; table++) {
    System.out.print("The ");
    System.out.print(table);
    System.out.println(" Times Table");
    System.out.println();
    for (int i = 0; i < 13; i++) {
        tt.println(i, num);
    }
}
```

Again the indentation clearly shows that the inner loop is inside the other. The final fix is to make the number of the table that is to be generated change for each execution of the outer loop. This is easily done since the number of the required table is actually the control variable of the outer loop, table. The inner loop will use this value rather than the command line argument. The command line argument is now in fact not used at all.

This gives the final loops as would be used in a complete program:

```
for (int table = 0; table < 13; table++) {
    System.out.print("The ");
    System.out.print(table);
    System.out.println(" Times Table");
}
for (int i = 0; i < 13; i++) {
```
