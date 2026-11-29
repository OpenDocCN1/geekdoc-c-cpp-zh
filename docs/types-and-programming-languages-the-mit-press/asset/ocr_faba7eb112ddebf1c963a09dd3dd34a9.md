+   4. We can avoid substitution altogether by introducing mechanisms such as explicit substitutions (Abadi, Cardelli, Curien, and Lévy, 1991a).

+   5. We can avoid variables altogether by working in a language based directly on combinators, such as *combinatory logic* (Curry and Feys, 1958; Barendregt, 1984)—a variant of the lambda-calculus based on combinators instead of procedural abstraction—or Backus' functional language FP (1978).

Each scheme has its proponents, and choosing between them is somewhat a matter of taste (in serious compiler implementations, there are also performance considerations, but these do not concern us here). We choose the third, which, in our experience, scales better when we come to some of the more complex implementations later in the book. The main reason for this is that it tends to fail catastrophically rather than subtly when it is implemented wrong, allowing mistakes to be detected and corrected sooner rather than later. Bugs in implementations using named variables, by contrast, have been known to manifest months or years after they are introduced. Our formulation uses a well-known technique due to Nicolas de Bruijn (1972).

# 6.1 Terms and Contexts

De Bruijn's idea was that we can represent terms more straightforwardly—if less readably—by making variable occurrences *point directly* to their binders, rather than referring to them by name. This can be accomplished by replacing named variables by natural numbers, where the number k stands for “the variable bound by the k’th enclosing $\lambda$.” For example, the ordinary term $\lambda x.x$ corresponds to the nameless term $\lambda.\lambda.0$, while $\lambda x.\lambda y.(x\ y)(x\ x)$ corresponds to $\lambda.\lambda.\ 1\ (0\ 1)$. Nameless terms are also sometimes called *de Bruijn terms*, and the numeric variables in them are called *de Bruijn indices*.¹ Compiler writers use the term “static distances” for the same concept.

# 6.1.1 EXERCISE [★]: For each of the following combinators

```
c0 = \s. \z. z;
c2 = \s. \z. s (s z);
plus = \m. \n. \s. \z. m s (n s z);
fix = \f. (\f. \x. f (y. (x x) y)); (\f. \x. f (y. (x x) y));
foo = (\x. (\x. x)) (\x. x);
```

write down the corresponding nameless term.