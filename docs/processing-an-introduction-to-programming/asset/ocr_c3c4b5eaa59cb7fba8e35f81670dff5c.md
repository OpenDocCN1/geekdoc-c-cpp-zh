We can then use our roll() function to assign a value to each of these two variables:

```
die1 = roll();
die2 = roll();
```

Afterward, we can display the values of both of these variables in the console by making the following changes to our call to the println() function:

```
println(die1 + " " + die2);
```

After we make these changes to our setup() function, our program consists of the following:

```
void setup()
{
  int die1;
  int die2;

  die1 = roll();
  die2 = roll();

  println(die1 + " " + die2);
}

int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

Now, each time the program is run, the roll() function is called twice, once for each die, and the values of the two dice are displayed in the console:

2 6

Suppose that we would like to create a game in which we roll these two dice repeatedly until the dice match. In other words, we would like to roll as long as the two dice do not match. To achieve this repetition, we can insert the following do-while statement:

```
void setup()
{
  int die1;
  int die2;
```