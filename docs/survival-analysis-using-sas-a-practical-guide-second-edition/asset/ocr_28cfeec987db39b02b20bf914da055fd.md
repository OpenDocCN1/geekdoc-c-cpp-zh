new PROC LIFETEST step for each variable tested. Of course, if a variable has more than two values, the STRATA statement treats each value as a separate group while the TEST statement treats the variable as a quantitative measure.

What happens when you include both a STRATA statement and a TEST statement? Adding a TEST statement has no effect whatever on the results from the STRATA statement. This fact implies that the hypothesis test produced by the STRATA statement in no way controls for the variables listed in the TEST statement. On the other hand, the TEST statement can produce quite different results, depending on whether you also have a STRATA statement. When you have a STRATA statement, the log-rank and Wilcoxon statistics produced by the TEST statement are first calculated within strata and then averaged across strata. In other words, they are stratified statistics that control for whatever variable or variables are listed in the STRATA statement. Suppose, for example, that for the myelomatosis data, we want to test the effect of the treatment while controlling for renal function. We can submit these statements:

```
PROC LIFETEST DATA=myel1;
TIME dur*status(0);
STRATA renal;
TEST treat;
RUN;
```

The resulting log-rank chi-square for TREAT is 5.791 with a p-value of .016. This result is in sharp contrast with the unstratified chi-square of only 1.3126 that we saw earlier in this chapter (Output 3.7).

An alternative way to get a stratified test comparing survivor functions for different groups is to use the GROUP option in the STRATA statement, as follows:

```
PROC LIFETEST DATA=myel1;
TIME dur*status(0);
STRATA renal / GROUP=treat;
RUN;
```

This produces the same log-rank chi-square for TREAT of 5.791 with a p-value of .016. But the advantage of this approach is that the GROUP variable (unlike a variable in the TEST statement) can have more than two categories. As we'll see in Chapter 5, "Estimating Cox Regression Models with PROC PHREG," you can also get nearly identical results using PROC PHREG with stratification and the score test.