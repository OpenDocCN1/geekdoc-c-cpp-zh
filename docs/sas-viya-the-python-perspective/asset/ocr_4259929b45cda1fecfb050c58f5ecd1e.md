only a few options of the glm action. For example, to display only the parameter estimation table, you specify the names of the output table in the display option and rerun the linear1 model:

```
In [4]: linear1.display.names = ['ParameterEstimates']
...: linear1()
Out[4]:
ParameterEstimates
```

| Effect | Parameter | DF | Estimate | StdErr | tValue |
|---|---|---|---|---|---|
| 0 | Intercept | Intercept | 1 | 68124.606698 | 3278.9190925 |
| | | | | 20.776543969 | 1.006169E-66 |
| 1 | MPG_City | MPG_City | 1 | -1762.135298 | 158.15875785 |
| | | | | -11.14156005 | 1.783404E-25 |

So far, we have only used the glm action example to estimate the parameters of the linear regression model. We haven't used the model to predict MSRP values of the cars. For prediction, you must specify an output table using the output option. You can also delete the display.names option in order to request all result tables:

```
In [5]: del linear1.display.names
...: result1 = conn.CASTable('cas.MSRPPrediction')
...: result1.replace = True
...: linear1.output.casout = result1
...: linear1.output.copyvars = 'all';
...: linear1()
```

```
Out[5]:
...output clipped...
```

[OutputCasTables]

| Label | Rows | Columns | \\ | Name |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | MSRPPrediction | 428 | 1 |

casTable

| 0 | CASTable('MSRPPrediction', caslib='C... |

In the preceding example, a new CAS table MSRPPredicton is defined and then used in the output option. When you submit the code, the glm action