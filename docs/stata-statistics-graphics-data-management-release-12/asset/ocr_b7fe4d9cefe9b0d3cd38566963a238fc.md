All estimation problems begin with

```
M = moptimize_init()
```

The returned value M is called a problem handle, and from that point on, you will pass M to every other moptimize() function you call. M contains the details of your problem. If you were to list M, you would see something like

```
: M
Ox15369a
```

0x15369a is in fact the address where all those details are stored. Exactly how M works does not matter, but it is important that you understand what M is. M is your problem. In a more complicated problem, you might need to perform nested optimizations. You might have one optimization problem, and right in the middle of it, even right in the middle of evaluating its log-likelihood function, you might need to set up and solve another optimization problem. You can do that. The first problem you set up as M = moptimize_init(). The second problem you would set up as M2 = moptimize_init(). moptimize_init() does not care whether you call its result M or M2 or anything else to which problem you were referring by whether you used M1 or M2 as the argument to its moptimize() functions. As another example, you might have one optimization problem, M = moptimize_init(), and halfway through it, decide you want to try something wild. You could code M2 = M, thus making a copy of the problem, use the moptimize*() functions with M2, and all the while your original problem would remain undisturbed.

Having obtained a problem handle, that is, having coded M = moptimize_init(), you now need to fill in the details of your problem. You do that with the moptimize_init.*() functions. The order in which you do this does not matter. We first informed moptimize() of the identity of the evaluator function:

```
: moptimize_init_evaluator(M, &linregval())
```

We must also inform moptimize() as to the type of evaluator function linregval() is, which we could do by coding

```
: moptimize_init_evaluatortype(M, "lf")
```

We did not bother, however, because type lf is the default.

After that, we need to inform moptimize() as to the identity of the dependent variables:

```
: moptimize_init_depvar(M, 1, "mpg")
```

Dependent variables play no special role in moptimize(); they are merely something that are remembered so that they can be passed to the evaluator function that we write. One problem might have no dependent variables and another might have lots of them. moptimize_init_depvar(M, i, y) second argument specifies which dependent variable is being set. There is no requirement that the number of dependent variables match the number of equations. In the linear regression case, we have one dependent variable and two equations.

Next we set the independent variables, or equivalently, the mapping of coefficients, into parameters. When we code

```
: moptimize_init_eq_indepvars(M, 1, "weight foreign")
```

we are stating that there is a parameter, p1 = X1 x b1 : + c1, and that X1 = (weight, foreign). Thus b1 contains two coefficients, that is, p1 = (weight,foreign) x (b11, b12)' : + c1. Actually, we have not yet specified whether there is a constant, c1, on the end, but if we do