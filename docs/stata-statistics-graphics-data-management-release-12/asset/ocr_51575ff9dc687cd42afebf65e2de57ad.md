not specify otherwise, the constant will be included. If we want to suppress the constant, after coding moptimize_init_eq_indepvars(M, 1, "weight foreign"), we would code moptimize_init_eq_cons(M, 1, "off"). The 1 says first equation, and the "off" says to turn the constant off.

As an aside, we coded moptimize_init_eq_indepvars(M, 1, "weight foreign") and so specified that the independent variables were the Stata variables weight and foreign, but the independent variables do not have to be in Stata. If we had a 74 x 2 matrix named data in Mata that we wanted to use, we would have coded moptimize_init_eq_indepvars(M, 1, data).

To define the second parameter, we code

```
: moptimize_init_eq_indepvars(M, 2, "")
```

Thus we are stating that there is a parameter, p2 = X2 x b2 : + c2, and that X2 does not exist, leaving p2 = c2, meaning that the second parameter is a constant.

Our problem defined, we code

```
: moptimize(M)
```

to obtain the solution, and we code

```
: moptimize_result_display(M)
```

to see the results. There are many moptimize_result_*() functions for use after the solution is obtained.

# The type d, lf*, gf, and q evaluators

Above we wrote our evaluator function in the style of type lf. moptimize() provides four other evaluator types—called types d, lf*, gf, and q—and each have their uses.

Using type lf above, we were required to calculate the observation-by-observation log likelihoods and that was all. Using another type of evaluator, say, type d, we are required to calculate the overall log likelihood, and optionally, its first derivatives, and optionally, its second derivatives. The corresponding evaluator types are called d0, d1, and d2. Type d is better than type lf because if we do calculate the derivatives, then moptimize() can execute more quickly and it can produce a slightly more accurate result (more on accuracy below), but numerical derivatives are not involved). These speed and accuracy gains justify type d1 and d2, but what about type d0? For many optimization problems, type d0 is redundant and amounts to nothing more than a slight variation on type lf. In these cases, type d0's justification is that if we want to write a type d1 or type d2 evaluator, then it is usually easiest to start by writing a type d0 evaluator. Make that work, and then add to the code all to convert our type d0 evaluator into a type d1 evaluator, make that work, and then, if we are going all the way to type d2, add the code to convert our type d1 evaluator into a type d2 evaluator.

For other optimization problems, however, there is a substantive reason for type d0's existence. Type lf requires observation-by-observation values of the log-likelihood function, and for some likelihood functions, those simply do not exist. Think of a panel-data model. There may be observations within each of the panels, but there is no corresponding log-likelihood value for each of them. The log-likelihood function is defined only across the entire panel. Type lf cannot handle problems like that. Type d0 can.