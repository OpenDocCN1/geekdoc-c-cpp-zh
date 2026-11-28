```
else if(score == 99)
{
    Console.WriteLine("Missed it by THAT much."); // Get Smart reference, anyone?
}
else if(score == 0)
{
    Console.WriteLine("You must have been TRYING to get that bad of a score.");
}
else
{
    Console.WriteLine("Ah, come on! That's just boring.");
    Console.WriteLine("Seriously. Next time pick a more interesting score.");
}
```

In this code, one (and only one) of the blocks will get executed, based on the score.

I should point out that while most of the `if` and `else` blocks that we've looked at so far have had only one statement in them, that's not a requirement. You can have as much code inside of each set of curly braces as you want.

# Curly Braces Not Always Needed

So far, our examples have always had a block of code after the `if` or `else` statement, surrounded by curly braces. If you have exactly one statement, then you don't actually need the curly braces. So we could have written the previous code like this:

```
if(score == 100)
    Console.WriteLine("Perfect score! You win!");
else if(score == 99)
    Console.WriteLine("Missed it by THAT much."); // Get Smart reference, anyone?
else if(score == 0)
    Console.WriteLine("You must have been TRYING to get that bad of a score.");
else
{
    Console.WriteLine("Ah, come on! That's just boring.");
    Console.WriteLine("Seriously. Next time pick a more interesting score.");
}
```

As you can see from that last part, if you have multiple statements, you will always need the curly braces.

In a lot of cases, if it's just a single line, it can be more readable to leave off the curly braces, which have a tendency to add a lot of mental weight to the code. So the code feels lighter without them.

It's important to remember one maintenance problem when you leave off the curly braces. There's a danger that as you make changes to your code later on, you might accidentally add in the new lines and *forget* to add the curly braces. This completely change the way the code is executed, as shown here:

```
if(score == 100)
    Console.WriteLine("Perfect score! You win!");
    Console.WriteLine("That's awesome!"); // Inadvertently executed every time.
```

Remember, whitespace doesn't matter in C#, so even though that last statement *looks* like it belongs in the `if` statement, it actually isn't in there. The middle line will only be executed when the condition is met, but the last line will always be executed, because it isn't in the `if` statement.