```
38         end;
39
40         skip_0_0:
41         label P_TargetBuy = 'Predicted: T...
42         if ( _badval_ eq 0) and not missin...
43             if (_linp_ > 0) then do;
44             P_TargetBuy = 1 / (1+exp(-_...
45             end; else do;
46             P_TargetBuy = exp(_linp_) /...
47             end; end;
48         end; else do;
49             _linp_ = .;
50             P_TargetBuy = .;
51         end;
52
```

CAS also provides several useful data set options that can interact with an analytical action. For example, to build multiple logistic regressions (one for each level of a categorical variable), you can simply use the groupby option for the Organics data set.

```
In [11]: organics.groupby = ['DemGender']
....: result = organics.logistic(
....:     target = 'TargetBuy',
....:     inputs = ['DemAge', 'Purchase_3mon',
....:             'Purchase_6mon'],
....:     )
```

NOTE: Convergence criterion (GCONV=1E-8) satisfied.
NOTE: Convergence criterion (GCONV=1E-8) satisfied.
NOTE: Convergence criterion (GCONV=1E-8) satisfied.

There are three convergence messages for the three logistic models that are trained for the female customers, male customers, and customers who didn't provide gender information. You can loop through the results and generate the parameter estimations:

```
In [12]: for df in result:
....:     if 'ParameterEstimates' in df:
....:         print(result[df]
([['Effect','Parameter','Estimate']])
....:     print('')
....:
```