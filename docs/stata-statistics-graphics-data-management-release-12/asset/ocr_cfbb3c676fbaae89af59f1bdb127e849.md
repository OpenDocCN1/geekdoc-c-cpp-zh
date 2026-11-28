myeval() is a type d0 evaluator. Type d0 evaluators are never asked to calculate g or H. Type d0 is the default type but, if we were worried that it was not, we could set the evaluator type before invoking optimize() by coding

```
optimize_init_evaluatortype(S, "d0")
```

Here are the code outlines of the three types of evaluators:

```
void d0_evaluator(todo, p, v, g, H)
{
    v = ...
}

void d1_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
    }
}

void d2_evaluator(todo, p, v, g, H)
{
    v = ...
    if (todo>=1) {
        g = ...
        if (todo==2) {
            H = ...
        }
    }
}
```

Here is the code outline where there are three additional user arguments to the evaluator:

```
void d0_user3_eval(todo, p, u1, u2, u3, v, g, H)
{
    v = ...
}
```

# Example of d0, d1, and d2

We wish to find the p1 and p2 corresponding to the maximum of

```
v = exp(-p_1^2 - p_2^2 - p_1,p_2 + p_1 - p_2 - 3)
```