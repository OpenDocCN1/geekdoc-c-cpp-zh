This statement produces another line of console output:

Hello!

Finally, the last statement of the greet() function is performed:

```
void greet()
{
  println(" Beginning the greet() function..." );
  println(" Hello!" );
  println(" The greet() function has finished." );
}
```

This statement also produces a line of console output:

The greet() function has finished.

The performance of the statements in the body of the greet() function is now complete. What happens next? When the performance of the statements in the body of a function has been completed, the flow of execution always returns to the point from which the function was called. Thus, once Processing reaches the end of the body of the greet() function, the flow of execution then returns to the exact point in the setup() function where the greet() function was called.

```
void setup()
{
  println("Beginning the setup() function..." );
  greet(); <--
  println("The setup() function has finished.");
}
void greet()
{
  println(" Beginning the greet() function..." );
  println(" Hello!" );
  println(" The greet() function has finished." );
}
```

Flow of execution returns to the point from which the function was called.