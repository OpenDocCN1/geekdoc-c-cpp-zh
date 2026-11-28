
Below we use the functions to find the value of x that maximizes y = exp(-x^2 + x - 3):

```
void myeval(todo, x, y, g, H)
{
    y = exp(-x^2 + x - 3)
}

note: argument todo unused
note: argument g unused
note: argument H unused

S = optimize_init()
optimize_init_evaluator(S, &myeval())
optimize_init_params(S, 0)
x = optimize(S)

Iteration 0: f(p) = 0.04978707
Iteration 1: f(p) = 0.04978708
Iteration 2: f(p) = 0.06381186
Iteration 3: f(p) = 0.06392796
Iteration 4: f(p) = 0.06392796

x
-0.8
```

## Notation

We wrote the above in the way that mathematicians think, that is, optimizing y = f(x). Statisticians, on the other hand, think of optimizing s = f(b). To avoid favoritism, we will write v = f(p) and write the general problem with the following notation:

- Maximize or minimize v = f(p),
- v: a scalar
- p: 1 x p
- subject to the constraint Cp' = c,
- C: nc x p (nc = 0 if no constraints)
- c: nc x 1
- where g, the gradient vector, is g = f'(p) = df/dp,
- g: 1 x np
- and H, the Hessian matrix, is H = f''(p) = d^2f/dpdp'
- H: np x np

## Type d evaluators

You must write an evaluator function to calculate f() before you can use the optimization functions. The example we showed above was of what is called a type d evaluator. Let's stay with that.

The evaluator function we wrote was

```
void myeval(todo, x, y, g, H)
{
    y = exp(-x^2 + x - 3)
}
```

All type d evaluators open the same way,

```
void evaluator(todo, x, y, g, H)
```

although what you name the arguments is up to you. We named the arguments the way that mathematicians think, although we could just as well have named them the way that statisticians think:

```
void evaluator(todo, b, s, g, H)
```

To avoid favoritism, we will write them as

```
void evaluator(todo, p, v, g, H)
```

that is, we will think in terms of optimizing v = f(p).

Here is the full definition of a type d evaluator:

```
void evaluator(real scalar todo, real rowvector p, v, g, H)
```

where v, g, and H are values to be returned:

- v: real scalar
- g: real rowvector
- H: real matrix

evaluator() is to fill in v given the values in p and optionally to fill in g and H, depending on the value of todo:

| todo | Required action by evaluator() |
|---|---|
| 0 | calculate v = f(p) and store in v |
| 1 | calculate v = f(p) and g = f'(p) and store in v and g |
| 2 | calculate v = f(p), g = f'(p), and H = f''(p) and store in v, g, and H |

evaluator() may return v=. if f() cannot be evaluated at p. Then g and H need not be filled in even if requested.

An evaluator does not have to be able to do all of this. In the first example, myeval() could handle only todo = 0. There are three types of type d evaluators:

| d type | Capabilities expected of evaluator() |
|---|---|
| d0 | can calculate v = f(p) |
| d1 | can calculate v = f(p) and g = f'(p) |
| d2 | can calculate v = f(p) and g = f'(p) and H = f''(p) |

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

## Example of d0, d1, and d2

We wish to find the p1 and p2 corresponding to the maximum of

```
v = exp(-p_1^2 - p_2^2 - p_1,p_2 + p_1 - p_2 - 3)
```

## A d0 solution to the problem would be

```
void eval0(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
}

note: argument todo unused
note: argument g unused
note: argument H unused

S = optimize_init()
optimize_init_evaluator(S, &eval0())
optimize_init_params(S, (0,0))
p = optimize(S)

Iteration 0:   f(p) = 0.04978707   (not concave)
Iteration 1:   f(p) = 0.12813024
Iteration 2:   f(p) = 0.13495896
Iteration 3:   f(p) = 0.13533527
Iteration 4:   f(p) = 0.13533528

p       1    2
    1   1   -1
```

## A d1 solution to the problem would be

```
void eval1(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
    if (todo==1) {
        g[1] = (-2*p[1] - p[2] + 1)*v
        g[2] = (-2*p[2] - p[1] - 1)*v
    }
}

note: argument H unused

S = optimize_init()
optimize_init_evaluator(S, &eval1())
optimize_init_evaluatortype(S, "d1")      <- important
optimize_init_params(S, (0,0))
p = optimize(S)

Iteration 0:   f(p) = 0.04978707   (not concave)
Iteration 1:   f(p) = 0.12813024
Iteration 2:   f(p) = 0.13495896
Iteration 3:   f(p) = 0.13533527
Iteration 4:   f(p) = 0.13533528

p       1    2
    1   1   -1
```

The d1 solution is better than the d0 solution because it runs faster and usually is more accurate. Type d1 evaluators require more code, however, and deriving analytic derivatives is not always possible.

## A d2 solution to the problem would be

```
void eval2(todo, p, v, g, H)
{
    v = exp(-p[1]^2 - p[2]^2 - p[1]*p[2] + p[1] - p[2] - 3)
    if (todo==1) {
        g[1] = (-2*p[1] - p[2] + 1)*v
        g[2] = (-2*p[2] - p[1] - 1)*v
        if (todo==2) {
            H[1,1] = -2*v + (-2*p[1]-p[2]+1)^2*g[1]
            H[2,1] = -4*v + (-2*p[2]-p[1]-1)*g[1]
            H[2,2] = -2*v + (-2*p[2]-p[1]-1)^2*g[2]
            _makesymmetric(H)
        }
    }
}
```

```
S = optimize_init()
optimize_init_evaluator(S, &eval2())
optimize_init_evaluatortype(S, "d2") <- important
optimize_init_params(S, (0,0))
p = optimize(S)
```

```
Iteration 0: f(p) = 0.04978707 (not concave)
Iteration 1: f(p) = 0.12513026
Iteration 2: f(p) = 0.29505705
Iteration 3: f(p) = 0.13533527
Iteration 4: f(p) = 0.13533528

p
```

| 1 | 2 |
|---|---|
| 1 | -1 |

A d2 solution is best because it runs fastest and usually is the most accurate. Type d2 evaluators require the most code, and deriving analytic derivatives is not always possible.

In the d2 evaluator eval2(), note our use of :makesymmetric(). Type d2 evaluators are required to return H as a symmetric matrix; filling in just the lower or upper triangle is not sufficient. The easiest way to do that is to fill in the lower triangle and then use _makesymmetric() to reflect the lower off-diagonal elements; see [M-5] makesymmetric().

## d1debug and d2debug

In addition to evaluator types "d0", "d1", and "d2" that are specified in optimize_init_evaluatortype(S, "evaluatortype()"), there are two more: "d1debug" and "d2debug". They assist in coding d1 and d2 evaluators.

In Example of d0, d1, and d2 above, we admit that we did not correctly code the functions eval1() and eval2() at the outset, before we saw them. In both cases, that was because we had taken the derivatives incorrectly. The problem was not with our code but with our math. d1debug and d2debug helped us find the problem.

d1debug is an alternative to d1. When you code optimize_init_evaluatortype(S, "d1debug"), the derivatives you calculate are not taken seriously. Instead, optimize() calculates its own numerical derivatives and uses those. Each time optimize() does that, however, it compares your derivatives to the ones it calculated and gives you a report on how they differ. If you have coded correctly, they should not differ by much.

d2debug does the same thing, but for d2 evaluators. When you code optimize_init_evaluatortype(S, "d2debug"), optimize() uses numerical derivatives but, each time, optimize() gives you a report on how much your results for the gradient and for the Hessian differ from the numerical calculations.

For each comparison, optimize() reports just one number: the mreldif() (see [M-5] reldif()) between your results and the numerical ones. When you have done things right, gradient vectors will differ by approximately 1e-12 or less and Hessians will differ by 1e-7 or less.

When differences are large, you will want to see not only the summary comparison but also the full vectors and matrices so that you can compare your results element by element with those calculated numerically. Sometimes the error is in one element and not the others. To do this, set the trace level with optimize_init_tracelevel(S, tracelevel) before issuing optimize(). Code optimize_init_tracelevel(S, "gradient") to get a full report on the gradient comparison, or set optimize_init_tracelevel(S, "hessian") to get a full report on the gradient comparison and the Hessian comparison.

## Type gf evaluators

In some statistical applications, you will find gf0, gf1, and gf2 more convenient to code than d0, d1, and d2. The gf stands for general form.

In statistical applications, one tends to think of a dataset of values arranged in matrix X, the rows of which are observations. A function h(p, X[i, .]) can be calculated for each row separately, and it is the sum of those resulting values that forms the function f(p) that is to be maximized or minimized.

The gf0, gf1, and gf2 methods are for such cases.

In a type d0 evaluator, you return scalar v = f(p).

In a type gf0 evaluator, you return a column vector v such that colsum(v) = f(p).

In a type d1 evaluator, you return v = f(p) and you return a row vector g = f'(p).

In a type gf1 evaluator, you return v such that colsum(v) = f(p) and you return matrix g such that colsum(g) = f'(p).

In a type d2 evaluator, you return v = f(p), g = f'(p), and you return H = f''(p).

In a type gf2 evaluator, you return v such that colsum(v) = f(p), g such that colsum(g) = f'(p), and you return H = f''(p). This is the same H returned for d2.

The code outline for type gf evaluators is the same as those for d evaluators. For instance, the outline for a gf2 evaluator is

```
void gf2_evaluator(todo, p, v, g, H)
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
