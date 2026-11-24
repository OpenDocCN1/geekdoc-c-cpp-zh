the result is simply y. It turns out that it is only in these particular nonterminating cases that the two orders may give different results. The Church-Rosser theorem (also called the confluence property or the diamond property) states that if a \(\lambda\) calculus expression can be evaluated in two different ways and both ways terminate, both ways will yield the same result (Church and Rosser, 1936).

Also, if there is a way for an expression to terminate, using normal order will cause the termination. In other words, normal order is best if you want to avoid infinite loops. Consider a similar example, written in the C programming language:

```
int loop() {
    return loop();
}
```

```
int f(int x, int y) {
    return x;
}
```

```
int main() {
    return f(3, loop());
}
```

In this case, using applicative order will cause the program to hang, because the second argument loop() will be evaluated. Using normal order will terminate because the unneeded y variable will never be evaluated.

Though normal order is better in this respect, applicative order is the one used by most programming languages. Why? Consider the function f(x) = x + x. To find f(4/2) using normal order, we hold off on evaluating the argument until after placing the argument in the function, so it yields

\(f(4/2) = 4/2 + 4/2 + 2 = 2 + 2 = 4,\)

and the division needs to be done twice. If we use applicative order, we get

\(f(4/2) = f(2) = 2 + 2 = 4,\)

which requires only one division.

Since applicative order avoids repetitive computations, it is the preferred method of evaluation in most programming languages, where short execution time is critical. Some functional programming languages, such as Haskell, use call-by-need evaluation, which will avoid performing unneeded computations (such as loop() above) yet will memoize the values of needed arguments (such as 4/2 above) so that