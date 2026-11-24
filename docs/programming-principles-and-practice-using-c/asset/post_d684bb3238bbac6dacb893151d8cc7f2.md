
So we got a very nice program that just didn't do the right thing. That's dangerous. It is especially dangerous because it gives the right answer in many cases. For example, 1+2+3 gives the right answer (6) because 1+(2+3) equals (1+2)+3. What fundamentally, from a programming point of view, did we do wrong? We should always ask ourselves this question when we have found an error. That way we might avoid making the same mistake again, and again, and again.

Fundamentally, we just looked at the code and guessed. That's rarely good enough! We have to understand what our code is doing and we have to be able to explain why it does the right thing.

Analyzing our errors is often also the best way to find a correct solution. What we did here was to define expression() to first look for a Term and then, if that Term is followed by a + or a -, look for an Expression. This really implements a slightly different grammar:

```
Expression:
Term
Term '+' Expression    // addition
Term '-' Expression   // subtraction
```

The difference from our desired grammar is exactly that we wanted 1-2-3 to be the Expression 1-2 followed by - followed by the Term 3, but what we got here was the Term 1 followed by - followed by the Expression 2-3; that is, we wanted 1-2-3 to mean (1-2)-3 but we got 1-(2-3).

Yes, debugging can be tedious, tricky, and time-consuming, but in this case we are really working through rules you learned in primary school and learned to avoid without too much trouble. The snag is that we have to teach the rules to a computer - and a computer is a far slower learner than you are.

Note that we could have defined 1-2-3 to mean (1-(2-3) rather than ((1-2)-3 and avoided this discussion altogether. Often, the trickiest programming problems come when we must match conventional rules that were established by and for humans long before we started using computers.

## 6.5.2.3 Expressions: third time lucky

So, what now? Look again at the grammar (the correct grammar in §6.5.2): any Expression starts with a Term and such a Term can be followed by a + or a -. So, we have to look for a Term, see if it is followed by a + or a -, and keep doing that until there are no more plusses or minuses. For example:

```
double expression()
{
    double left = term();    // read and evaluate a Term
    Token t = get_token();   // get the next token
}
```

```
while (t.kind == '+' || t.kind == '-') { // look for a + or a -
    if (t.kind == '+')
        left = term(); // evaluate Term and add
    else
        left = term(); // evaluate Term and subtract
    t = get_token();
}
return left; // finally: no more + or -; return the answer
}
```

This is a bit messier: we had to introduce a loop to keep looking for pluses and minuses. We also got a bit repetitive: we test for + and – twice and twice call get_token(). Because it obscures the logic of the code, let's just get rid of the duplication of the test for + and -:

```
double expression()
{
    double left = term(); // read and evaluate a Term
    Token t = get_token(); // get the next token
    while (true) {
        switch (t.kind) {
        case '+':
            left = term(); // evaluate Term and add
            t = get_token();
            break;
        case '-':
            left = term(); // evaluate Term and subtract
            t = get_token();
            break;
        default:
            return left; // finally: no more + or -; return the answer
        }
    }
}
```

Note that – except for the loop – this is actually rather similar to our first try (§6.5.3.1). What we have done is to remove the mention of expression() within expression() and replace it with a loop. In other words, we translated the Expression in the grammar rules for Expression into a loop looking for a Term followed by a + or a –.

## 6.5.3 Terms

The grammar rule for Term is very similar to the Expression rule:

```
Term:
Primary
Term '*' Primary
Term '/' Primary
Term '%' Primary
```

Consequently, the code should be very similar also. Here is a first try:

```
double term()
{
    double left = primary();
    Token t = get_token();
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = get_token();
            break;
        case '/':
            left /= primary();
            t = get_token();
            break;
        case '%':
            left %= primary();
            t = get_token();
            break;
        default:
            return left;
        }
    }
}
```

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_228_0.png)

Unfortunately, this doesn't compile: the remainder operation (%) is not defined for floating-point numbers. The compiler kindly tells us so. When we answered question 4 above — "Should we also allow floating-point inputs?" — with a confident "Sure!" we actually hadn't thought the issue through and fell victim to feature creep. That always happens! So what do we do about it? We could at run-time check that both operands of % are integers and give an error if they are not. Or we could simply leave % out of our calculator. Let's take the simplest choice for now. We can always add % later; see §7.5.

After we eliminate the % case, the function works: terms are correctly parsed and evaluated. However, an experienced programmer will notice an undesirable detail that makes term() unacceptable. What would happen if you entered 20? You can't divide by zero. If you try, the computer hardware will detect it and terminate your program with a somewhat unhelpful error message. An inexperienced programmer will discover this the hard way. So, we'd better check and give a decent error message:

```
double term()
{
    double left = primary();
    Token t = get_token();
    while (true) {
        switch (t.kind) {
        case '*':
            left *= primary();
            t = get_token();
            break;
        case '/':
            {
            double d = primary();
            if (d == 0) error("divide by zero");
            left /= d;
            t = get_token();
            break;
            }
        default:
            return left;
        }
    }
}
```

Why did we put the statements handling / into a block? The compiler insists. If you want to define and initialize variables within a switch-statement, you must place them inside a block.

## 6.5.4 Primary expressions

The grammar rule for primary expressions is also simple:

```
Primary:
Number
'(' Expression ')'
```

The code that implements it is a bit messy because there are more opportunities for syntax errors:

```
double primary()
{
    Token t = get_token();
    switch (t.kind) {
    case '(':        // handle '(' expression ')'
        double d = expression();
        t = get_token();
        if (t.kind != ')') error("')' expected");
        return d;
    case '8':        // we use '8' to represent a number
        return t.value;  // return the number's value
    default:
        error("primary expected");
    }
}
```

Basically there is nothing new compared to expression() and term(). We use the same language primitives, the same way of dealing with Tokens, and the same programming techniques.

## 6.6 Trying the first version

To run these calculator functions, we need to implement get_token() and provide a main(). The main() is trivial: we just keep calling expression() and printing out its result:

```
int main()
try {
    while (cin)
    cout << expression() << "\n";
    keep_window_open();
}
catch (exception& e) {
    cerr << e.what() << endl;
    keep_window_open();
    return 1;
}
catch (...) {
    cerr << "exception \n";
    keep_window_open();
    return 2;
}
```

The error handling is the usual "boilerplate" (§5.6.3). Let us postpone the description of the implementation of get_token() to §6.8 and test this first version of the calculator.

## TRY THIS

This first version of the calculator program (including get_token()) is available as file calculator0.cpp. Get it to run and try it out.

Unsurprisingly, this first version of the calculator doesn't work quite as we expected. So we shrug and ask, "Why not?" or rather, "So, why does it work the way it does?" and "What does it do?" Type a 2 followed by a newline. No response. Try another newline to see if it's asleep. Still no response. Type a 3 followed by a newline. No response! Type a 4 followed by a newline. It answers 2! Now the screen looks like this:

```
+   2
+   3
+   4
+   2
```

We carry on by typing 5+6+7. The program responds with a 5, so that the screen looks like this:

```
+   2
+   3
+   4
+   2
+   5+6+7
+   5
```

Unless you have programmed before, you are most likely very puzzled! In fact, even an experienced programmer might be puzzled. What's going on here? At this point, you try to get out of the program. How do you do this? We "forgot" to program an exit command, but an error will cause the program to exit, so you type an x and the program prints Bad token and exits. Finally, something worked as planned!

However, we forgot to distinguish between input and output on the screen. Before we try to solve the main puzzle, let's just fix the output to better see what we are doing. Adding an = to indicate output will do for now:
