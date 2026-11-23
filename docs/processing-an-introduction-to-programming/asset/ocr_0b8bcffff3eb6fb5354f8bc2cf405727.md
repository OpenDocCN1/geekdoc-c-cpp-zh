Let's add a comment to clarify the default logic of our else clause:

```
else // integer is 3
{
  println("Computer picks: Scissors!");
}
```

Our program is now

```
int integer;
integer = int( random(1, 4) );
println("integer is: " + integer);

if (integer == 1)
{
  println("Computer picks: Rock!");
}
else if (integer == 2)
{
  println("Computer picks: Paper!");
}
else // integer is 3
{
  println("Computer picks: Scissors!");
}
```

When we run this program, we do indeed get the output to the console that we expect:

```
integer is: 1
Computer picks: Rock!

or

integer is: 2
Computer picks: Paper!

or

integer is: 3
Computer picks: Scissors!
```

We can visualize the logic of this if-else-if-else statement with the following flowchart: