# Example 2

You now wish to do the same thing but using the Spearman rank-correlation coefficient. Mata has no function that will calculate that, but Stata has a command that does—see [R] spearman—so we will use the Stata command as our subroutine.

This time, we will assume that the data have been loaded into a Stata dataset:

```
. list

      var1   var2
 1.     22     29
 2.     17     33
 3.     21     26
 4.     20     32
 5.     16     35
```

For the first step,

```
. spearman var1 var2

Number of obs =       5
Spearman's rho =   -0.9000
Test of Ho: var1 and var2 are independent
    Prob > |t| =       0.0374
```

For the second step,

```
. mata
------------------------------------------------- mata (type end to exit) -----
: V1 = st_data(., "var1")
: info = cpermutesetup(V1)
: num = den = 0
: while ((V1=runiformint(rows(V1), 1:= J(0,1,.)) ) {
>     st_store(., "var1", V1)
>     rho = spearman("var1" var2")
>     if rho<_numscallar("r(rho)") {
>         if (rho>=.9 | rho>=.9) num++
>         den++
>     }
: }
: (num, den, num/den)
             1        2         3
   1     2      120  .0166666667
```

Only two of the permutations resulted in a rank correlation of at least .9 in magnitude.

In the code above, we obtained the rank correlation from r(rho) which, we learned from [R] spearman, is where spearman stores it.

Also note how we replaced the contents of var1 by st_store(). Our code leaves the dataset changed and so could be improved.