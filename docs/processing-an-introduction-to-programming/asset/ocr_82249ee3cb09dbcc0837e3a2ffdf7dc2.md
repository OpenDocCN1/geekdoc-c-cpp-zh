```
else
{
  println("Sorry, you lost.");
}
```

Now, when we run our program, the program displays the same message as before when a 6 is rolled:

```
Roll: 6
You won!
```

However, because of our added else clause, a message is also displayed indicating that the player has lost when something other than a 6 is rolled. For example,

```
Roll: 1
Sorry, you lost.
```

To summarize, the if clause specifies the statements to be performed whenever the condition is true

```
if (roll == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

and the else clause specifies the statements to be performed whenever the condition is false:

```
if (roll == 6)
{
  println("You won!");
}
else
{
  println("Sorry, you lost.");
}
```

We can visualize the logic of this if-else statement using the following flowchart:

![](bbox=[0.25, 0.81, 0.75, 0.93])