+   1. We add % as a Token.

+   2. We convert the doubles to ints so that we can use % on those ints.

Here is the added code in term():

```
case '%':
{
    double d = term());
    int t1 = int(left);
    int t2 = int(d);
    return t1%t2;
}
```

The int(d) is an explicit notation for turning the double into an int by truncating (that is, by throwing away whatever was after the decimal point). Unfortunately, it's redundant (see §3.9.2), but we prefer to indicate that we know a conversion is happening, that is, that we didn't just accidentally and implicitly convert a double to an int. This works in that we now get the correct results for integer operands. For example:

```
> 2%3;
= 0.
> 3%2;
= 1
> 5%3;
= 2
```

How should we handle operands that are not integers? What should be the result of

```
> 6.7%3.3;
```

There is no really good answer, so we'll prohibit the use of % on a floating-point argument. We check if the floating-point operands have fractional parts and give an error message if they do. Here is the resulting term():

```
double term()
{
    double left = primary();
    Token t = ts.get();        // get the next token from Token_stream

    while(true) {
        switch (t.kind) {
```