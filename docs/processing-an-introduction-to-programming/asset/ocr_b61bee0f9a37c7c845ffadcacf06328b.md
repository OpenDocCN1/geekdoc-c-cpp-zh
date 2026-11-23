Processing then goes on to test the condition in the else if clause and determines it to be true, so the statement it contains is performed, and the computer chooses “paper.” However, any remaining else if or else clauses are skipped over. In this particular case, it is the else clause that is not performed.

```
false
if (integer == 1)
{
    print("Computer picks: Rock");
}
true!
else if (integer == 2)
{
    print("Computer picks: Paper");
}
else
{
    print("Computer picks: Scissors");
}
```

Such skipping over unnecessary conditions is sometimes known as **short-circuit evaluation**.

As in an if-else statement, the else clause of an if-else-if-else statement defines the default actions. These are the statements that are performed only when all the preceding conditions of the if clause and any else if clauses have already been determined to be false. In our program, if the randomly chosen integer has already been determined to be neither 1 nor 2, then the only remaining possibility is for the integer to be 3, and in this case, the computer should pick “scissors.” This is why the else clause was used for the “scissors” case.

```
false
if (integer == 1)
{
    print("Computer picks: Rock");
}
false
else if (integer == 2)
{
    print("Computer picks: Paper");
}
else
{
    print("Computer picks: Scissors");
}
```