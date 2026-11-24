First, expression() is completely straightforward; it has one argument (ts) and two local variables (left and t):

```
```cpp
double expression(Token_stream& ts)
{
    double left = term(ts);
    Token t = ts.get();
    // ...
}
```
```

Second, term() is much like expression(), except that it has an additional local variable (d) that it uses to hold the result of a divisor for '/':

```
```cpp
double term(Token_stream& ts)
{
    double left = primary(ts);
    Token t = ts.get();
    // ...
    case '/':
    {
        double d = primary(ts);
        // ...
    }
    // ...
}
```
```

Third, primary() is much like term() except that it doesn't have a local variable left:

```
```cpp
double primary(Token_stream& ts)
{
    Token t = ts.get();
    switch (t.kind) {
    case '(':
    {
        double d = expression(ts);
        // ...
    }
    // ...
    }
}
```
```

Now they don't use any “sneaky global variables” and are perfect for our illustration: they have an argument, they have local variables, and they call each