

```python
...: model.output.casout = result1
...: model.output.copyvars = 'all'
...: del model.display
...: model()
```

The logistic action generates one more result table when a casout table is created. This table contains basic information about the casout table such as the name, the library, and the dimensions of the table.

[OutputCasTables]

| | casLib | Name | Label | Rows | Columns |
|---|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | predicted | | 1688948 | 37 |

casTable

| | |
|---|---|
| 0 | CASTable('predicted', caslib='CASUSE... |

You can print out the column names of the output table to see what new columns have been added. By default, the logistic action creates a new column _PRED_ for the estimated event probability.

```python
In [7]: result1.columns
Out[7]:
Index([ '_PRED_', 'ID', 'DemAffl1', 'DemAge', 'DemGender',
'DemHomeowner', 'DemAgeGroup', 'DemCluster',
'DemReg',
'DemTVReg', 'DemFlag1', 'DemFlag2', 'DemFlag3',
'DemFlag4',
'DemFlag5', 'DemFlag6', 'DemFlag7', 'DemFlag8',
'PromClass',
'PromTime', 'TargetBuy', 'Bought_Beverages',
'Bought_Bakery',
'Bought_Canned', 'Bought_Dairy', 'Bought_Baking',
'Bought_Frozen', 'Bought_Meat', 'Bought_Fruits',
'Bought_Vegetables', 'Bought_Cleaners',
'Bought_PaperGoods',
'Bought_Others', 'purchase_3mon', 'purchase_6mon',
'purchase_9mon', 'purchase_12mon']),
dtype='object')
```

You can use the data summary actions in the simple action set to look at the model output. For example, let's compare the average predicted probability of buying organic foods across different levels of DemGender:

```python
In [8]: result1.crosstab(row='DemGender', weight='_PRED_',
aggregators='mean')
```

Out[8]:

| | DemGender | |
|---|---|---|
| 0 | F | 0.343891 |
| 1 | M | 0.165559 |
| 2 | U | 0.076981 |

From the preceding output, it looks like female customers are more likely to purchase organic food, and the customers who didn't provide gender information are not interested in buying organic food. The ratio (0.343891/0.076981) between these two groups is approximately 5, which means female customers are five times more likely to purchase organic foods than the customers who didn't provide gender information.

The logistic action generates additional model diagnosis outputs. The following table summarizes the columns that a logistic action can generate as output.

| Option | Description |
|---|---|
| pred | The predicted value. If you do not specify any output statistics, the predicted value is named _PRED_, by default. |
| resraw | The raw residual. |
| xbeta | The linear predictor. |
| stdxbeta | The standard error of the linear predictor. |
| lcl | The lower bound of a confidence interval for the linear predictor. |
| ucl | The upper bound of a confidence interval for the linear predictor. |
| lclm | The lower bound of a confidence interval for the mean. |
| uclm | The upper bound of a confidence interval for the mean. |

| Variable | Description |
| :--- | :--- |
| h | The leverage of the observation. |
| reschi | The Pearson chi-square residual. |
| stdreschi | The standardized Pearson chi-square residual. |
| resdev | The deviance residual. |
| reslik | The likelihood residual (likelihood displacement). |
| reswork | The working residual. |
| difdev | The change in the deviance that is attributable to deleting the individual observation. |
| difchisq | The change in the Pearson chi-square statistic that is attributable to deleting the individual observation. |
| cbar | The confidence interval displacement, which measures the overall change in the global regression estimates due to deleting the individual observation. |
| alpha | The significance level used for the construction of confidence intervals. |

Similar to the code argument in the glm action for linear regression, SAS DATA step code can also be used to save a logistic model. You can score new data sets using the DATA step code in Python (using the runcode action from the datastep action set) or in a SAS language environment such as Base SAS or SAS Studio.

```python
In [9]: # example 4 score code
    ....: result = organics.logistic(
    ....:     target = 'TargetBuy',
    ....:     inputs = ['DemAge', 'Purchase_3mon',
    ....:             'Purchase_6mon'],
    ....:     code = {})
    ....: )
NOTE: Convergence criterion (GCONV=1E-8) satisfied.

In [10]: result['_code_']
```

```python
Out[10]:
Score Code

SASCode
0 /**************************************************...
1   Generated SAS Scoring Code
2   Date: 09Nov2016:13:33:15
3 ---------------------------------------------------*/
4
5 drop _badval_ _linp_ _temp_ _i_ _j_;
6   _badval_ = 0;
7   _linp_ = 0;
8   _temp_ = 0;
9   _i_ = 0;
10  _j_ = 0;
11
12 array _xrow_0_0_{4} _temporary_;
13 array _beta_0_0_{4} _temporary_ (...
14 -0.05743797902413
15 -1.6172314911858E-6
16 0.000003872414134);
17
18 if missing(purchase_3mon)
19 or missing(DemAge)
20 or missing(purchase_6mon)
21 then do;
22   _badval_ = 1;
23   goto skip_0_0;
24 end;
25
26 do _i_=1 to 4; _xrow_0_0_{_i} = ...
27
28 _xrow_0_0_[1] = 1;
29
30 _xrow_0_0_[2] = DemAge;
31

32 _xrow_0_0_[3] = purchase_3mon;
33

34 _xrow_0_0_[4] = purchase_6mon;
35

36 do _i_=1 to 4;
37 _linp_ + _xrow_0_0_{_i} * _be...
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

```python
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

```python
In [12]: for df in result:
....:     if 'ParameterEstimates' in df:
....:         print(result[df][['Effect','Parameter','Estimate']])
....:     print('')
....:
```

### Parameter Estimates

| DemGender | Effect | Parameter | Estimate |
|---|---|---|---|
| F | Intercept | Intercept | 2.181055 |
| F | DemAge | DemAge | -0.057016 |
| F | purchase_3mon | purchase_3mon | 0.000023 |
| F | purchase_6mon | purchase_6mon | 0.000038 |

### Parameter Estimates

| DemGender | Effect | Parameter | Estimate |
|---|---|---|---|
| M | Intercept | Intercept | 1.230455 |
| M | DemAge | DemAge | -0.056114 |
| M | purchase_3mon | purchase_3mon | -0.000091 |
| M | purchase_6mon | purchase_6mon | 0.000065 |

### Parameter Estimates

| DemGender | Effect | Parameter | Estimate |
|---|---|---|---|
| U | Intercept | Intercept | 0.211336 |
| U | DemAge | DemAge | -0.052621 |
| U | purchase_3mon | purchase_3mon | 0.000139 |
| U | purchase_6mon | purchase_6mon | -0.000046 |

Note that the groupby option in Python is very similar to the BY statement in the SAS language for by-group processing of repeated analytical contents. However, the BY statement requires the data set to be sorted by the variables that are specified in the BY statement. The groupby option does not require pre-sorted data. When the data set is distributed, the groupby option does not introduce additional data shuffling either.

## Decision Trees

Decision trees is a type of machine learning algorithm that uses recursive partitioning to segment the input data set and to make predictions within each segment of the data. Decision tree models have been widely used for predictive modeling, data stratification, missing value imputation, outlier detection and description, variable selection, and other areas of machine learning and statistical modeling. In this section, we focus on using

