Unfortunately, that doesn’t really make sense. How do we know where the expression ends so that we can look for a + or a –? Remember, our program reads left to right and can’t peek ahead to see if a + is coming. In fact, this expression() will never get beyond its first kind: expression() starts by calling expression() which starts by calling expression() and so on “forever”. This is called an infinite recursion and will in fact terminate after a short while when the computer runs out of memory to hold the “never-ending” sequence of calls of expression(). The term recursion is used to describe what happens when a function calls itself. Not all recursions are infinite, and recursion is a very useful programming technique (see §8.5.8).

# 6.5.2.2 Expressions: second try

So what do we do? Every Term is an Expression, but not every Expression is a Term; that is, we could start looking for a Term and look for a full Expression only if we found a + or a –. For example:

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token();   // get the next token
    switch (t.kind) {        // see which kind of token that is
    case '+':
        return left + expression(); // read and evaluate an Expression,
        // then do an add
    case '-':
        return left - expression(); // read and evaluate an Expression,
        // then do a subtraction
    default:
        return left;        // return the value of the Term
    }
}
```

This actually – more or less – works. We have tried it in the finished program and it parses every correct expression we throw at it (and no illegal ones). It even correctly evaluates most expressions. For example, 1+2 is read as a Term (with the value 1) followed by + followed by an Expression (which happens to be a Term with the value 2) and gives the answer 3. Similarly, 1+2+3 gives 6. We could go on for quite a long time about what works, but to make a long story short: How about 1–2–3? This expression() will read the 1 as a Term, then proceed to read 2–3 as an Expression (consisting of the Term 2 followed by the Expression 3). It will then subtract the value of 2–3 from 1. In other words, it will evaluate 1–(2–3). The value of 1–(2–3) is 2 (positive two). However, we were taught (in primary school or even earlier) that 1–2–3 means (1–2)–3 and therefore has the value –4 (negative four).