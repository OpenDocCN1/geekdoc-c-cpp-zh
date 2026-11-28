```
int score;
Console.WriteLine("Enter your score: ");
string scoreAsText = Console.ReadLine();
score = Convert.ToInt32(scoreAsText);

if (score == 100)
{
    // The stuff here inside of the if-statement's code
    // block only gets executed when the condition is met--
    // in this case, if the score is 100.
    Console.WriteLine("Perfect score! You win!");
}

// Everything down here, after the if-statement will
// also always be executed.
Console.ReadKey();
```

Remember back in Chapter 7, that I said the “=” operator doesn’t mean equals, like we find in math? Neither does the equality operator (“==”) that we see here, though it is much closer. In math, to say that two things are equal is an assertion that the two are exactly equivalent to each other, just written in different forms. The equality operator in C# is a little different, in that it is a check, or a query to see if two things currently have the same value. If they do, the comparison evaluates to true, and if not, the comparison evaluates to false.

# The 'else' Statement

So what if you want to do something in one case, but otherwise, do something else? For instance, what if you want to print out “You win!” if the student got 100, but “You lose!” if they didn’t? That’s easy to do, using an else block immediately after the if block:

```
if(score == 100)
{
    // This code gets executed when the condition is met.
    Console.WriteLine("Perfect score! You win!");
}
else
{
    // This code gets executed when it is not.
    Console.WriteLine("Not a perfect score. You lose.");
}
```

The thing to remember here (and use it to your advantage) is that one or the other block of code will be executed, but not both. If it does one, it won’t do the other, but it will for sure do one of them.

# 'else if' Statements

You can also get more creative with if and else, stringing together many of them:

```
if(score == 100)
{
    Console.WriteLine("Perfect score! You win!");
}
```