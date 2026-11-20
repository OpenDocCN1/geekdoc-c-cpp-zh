Run the program to see how much money you'll have in 20 years if you deposit $1,000 with an interest rate of 6%:

```
Principal (in dollars)..... 1000
Interest rate (decimal form).... 0.06
Number of years..... 20
After 20 years, you will have $3207.1354722128500
That fortune's between Batman and Scrooge McDuck!
```

We admit it's rather strange to see dollars and cents written with so many decimal places. In this case, you don't need all those digits to the right of the decimal point. Next, you'll learn how to round this long answer to the nearest dollars and cents.

# TRY IT OUT 7-1

The circus is looking for talent, and they think you're the one! They want to pay you $1 for balancing one cat on your head, $2 for balancing two cats on your head, $4 for balancing three cats, and so on, doubling the money with each cat you add to the stack! Write a program to find out how much money you get when you have n number of cats balanced on your head, where n is entered by the user. Is it enough to retire and buy a cat mansion?

# Rounding Methods

Sometimes you'll need to round numbers in your programs. For example, if your program finds the average number of children per household in your neighborhood, you don't want your program to display 2.25 (two and a quarter children per house). That wouldn't make any sense!

The Math object gives you three methods that round or chop numbers: Round(), Floor(), and Ceiling(). See Figure 7-1 for a quick overview of what each method does to a number.

Round(x) returns the whole number (or integer) nearest to x. Floor(x) returns the integer that's less than or equal to x, and Ceiling(x) returns the integer that's greater than or equal to x. Experiment with each of these different methods to see what results you get.

Let's use this rounding knowledge to fix the output of our interest calculator. Add the following statement after line 11 in Listing 7-2:

```
A = Math.Round(A)
```

After computing A, you round it and assign the rounded result back to A. When you run the program now with the same inputs, it will display $3207. Much better!