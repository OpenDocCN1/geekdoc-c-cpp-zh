Fundamentally, we just looked at the code and guessed. That's rarely good enough! We have to understand what our code is doing and we have to be able to explain why it does the right thing.

Analyzing our errors is often also the best way to find a correct solution. What we did here was to define expression() to first look for a Term and then, if that Term is followed by a + or a -, look for an Expression. Our code actually implements a slightly different grammar:

```
Expression:
Term
Term "+" Expression    // addition
Term "-" Expression    // subtraction
```

The difference from our desired grammar is exactly that we wanted 1-2-3 to be the Expression 1-2 followed by - followed by the Term 3, but what we got here was the Term 1 followed by - followed by the Expression 2-3. That is, we wanted 1-2-3 to mean (1-2)-3 but we got 1-(2-3).

Yes, debugging can be tedious, tricky, and time-consuming, but in this case, we are really working through rules you learned in primary school and learned to apply without too much trouble. The snag is that we have to teach the rules to a computer – and a computer is a far slower learner than you are.

We could have defined 1-2-3 to mean 1-(2-3) rather than (1-2)-3 and avoided this discussion altogether. Often, the trickiest programming problems come when we must match conventional rules that were established by and for humans long before we started using computers.

# 5.5.2.3 Expressions: third time lucky

So, what now? Look again at the grammar (the correct grammar in §5.5.2): any Expression starts with a Term and such a Term can be followed by a + or a -. So, we have to look for a Term, see if it is followed by a + or a -, and keep doing that until there are no more plusses or minuses. For example:

```
double expression() {
    double left = term();        // read and evaluate a Term
    Token t = get_token();       // get the next token
    while (t.kind=='+' || t.kind=='-') {    // look for a + or a -
        if (t.kind == '+')        // evaluate Term and add
            left += term();
        else
            left -= term();       // evaluate Term and subtract
        t = get_token();
    }
    return left;                 // finally: no more + or -; return the answer
}
```

This is a bit messier: we had to introduce a loop to keep looking for plusses and minuses. We also got a bit repetitive; we test for + and – twice and twice call get_token(). Because it obscures the logic of the code, let’s just get rid of the duplication of the test for + and -