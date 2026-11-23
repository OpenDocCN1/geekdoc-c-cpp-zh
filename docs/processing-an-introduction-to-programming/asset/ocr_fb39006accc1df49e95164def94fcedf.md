The second statement in the body of the setup() function is an assignment statement.

```
void setup()
{
  int dice;

  dice = roll(2);

  println(dice);
}
```

As always, the right-hand side of the assignment operator (=) is evaluated first.

```
dice = roll(2);
```

In this particular case, the right-hand side contains a call to the roll() function. Thus, at this point, the flow of execution jumps to the roll() function, bringing along a copy of the int value that we supplied as an argument to specify the number of dice—in this particular case, 2. We can visualize this as

```
void setup()
{
  int dice;

  dice = roll(2);
```

![](bbox=[0.335, 0.522, 0.705, 0.652])

The argument that we supplied in the function call is stored in the roll() function’s parameter variable, numberOfDice. We can visualize this as

```
int roll(int numberOfDice)
{
  int result = 0;

  for (int count = 1; count <= numberOfDice; count = count + 1)
  {
    result = result + int( random(1, 7) );
  }

  return result;
}
```