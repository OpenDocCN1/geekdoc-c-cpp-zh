# Chapter 8: Switch Case and Enums

Let's take a break from adding entire new language techniques to our arsenal, and go back to something a bit more basic—conditionally executing code (hey, not everything you learn will be as exciting as functions and program design!) Often times, you will write a long series of if-else statements to check many different conditions. For example, if you read in a key from the user, you may check it against five or more possible values; if you were writing a game, you might want to check things like pressing the left arrow, right arrow, up arrow, down arrow, or the spacebar. In this chapter, we'll learn how to conveniently write these multi-condition checks using switch case statements, and we'll also learn a little bit about how to create our own simple types that work very well with switch case statements.

Switch case statements are a substitute for long if statements that compare a single variable to several integral values. An integral value is simply a value that can be expressed as an integer, such as int or char.

The basic format for using switch case is outlined below. The value of the variable put in the switch is compared to the value following each of the cases, and when one value matches the value of the variable, the computer continues executing the program from that point until either the end of the switch case block, or a break statement is hit.

```
switch ( <variable> )
{
   case this-value:
      // Code to execute if <variable> == this-value
      break;
   case that-value:
      // Code to execute if <variable> == that-value
      break;
   // ...
   default:
      // Code to execute if <variable> does not equal the value following any
      // of the cases
      break;
}
```

The first case that has the value associated with the given variable will have the code following the colon executed. The default case will run if no other case does. Using default is optional, but it is wise to include it to handle unexpected cases.

Notice the use of break at the end of each chunk of code. Break prevents the program from falling through and executing the code in the following case statement—yes, that's a weird behavior! But that's how it works, so don't forget to put in your break statements unless you actually do want to use the fall through behavior.

The value you give for each case must be a constant integral expression. Sadly, it isn't legal to use case like this:

BAD CODE

```
int a = 10;
int b = 10;
```