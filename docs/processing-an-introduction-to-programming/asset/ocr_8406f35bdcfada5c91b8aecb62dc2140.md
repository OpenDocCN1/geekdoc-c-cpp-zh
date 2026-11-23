other than void, we have made a commitment to *returning* a value of that specified type. Thus, our roll() function must return a value of type int.

We return a value using a **return statement**. The basic form of a return statement consists of the keyword return, followed by the resulting value that is to be returned:

```
return value-to-return;
```

For our roll() function, we need to return the randomly chosen int value from 1 to 6 that we have stored in the result variable. Thus, we will insert the following statement at the end of the body of our function:

```
int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

Adding this return statement now ensures that a copy of the value stored in the result variable will be returned whenever the roll() function is called. Thus, after we make these changes, both the underlining and error message disappear. A return statement also causes the flow of execution to return immediately to the point from which the function was called. For this reason, the return statement is usually the last statement in the body of a function definition.

Our program is currently

```
void setup()
{
  int die,

  die = int( random(1, 7) );

  println(die);
}

int roll()
{
  int result;
  result = int( random(1, 7) );
  return result;
}
```

Our roll() function is ready to use. How should we call our new roll() function from the setup() function? Remember, our roll() function returns a value. Thus, any statement that contains a call to this function needs to make immediate use of this returned