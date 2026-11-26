
- 0 dtreeTrain Train Decision Tree
- 1 dtreeScore Score A Table Using Decision Tree
- 2 dtreesplit Split Tree Nodes
- 3 dtreePrune Prune Decision Tree
- 4 dtreeMerge Merge Tree Nodes
- 5 dtreeCode Generate score code for Decision Tree
- 6 forestTrain Train Forest
- 7 forestScore Score A Table Using Forest
- 8 forestCode Generate score code for Forest
- 9 gbtreeTrain Train Gradient Boosting Tree
- 10 gbtreeScore Score A Table Using Gradient Boosting Tree
- 11 gbtreecode Generate score code for Gradient Boosting Trees

The dtreeTrain action fits decision tree model for a categorical dependent variable or regression tree model for a continuous dependent variable.

Let's build a regression tree model using MPG_City to predict MSRP values of cars. In this example, we create the simplest regression tree that splits the root node into only two leaves (splitting the entire data into two partitions).

```
In [5]: cars = conn.CASTable('cars')
...:
...: output1 = conn.CASTable('treeModel1')
...: output1.replace = True;
...:
...: tree1 = cars.dtreeTrain()
...: tree1.target = 'MSRP'
...: tree1.inputs = ['MPG_City']
...: tree1.casout = output1
...: tree1.maxlevel = 2
...: tree1()
...:
...: output1[['_NodeID_',
'_Parent_','_Mean_','_NodeName_','_PBLower0_',
'_PBUpper0_']].head()
Out[5]:
[Fetch]
Selected Rows from Table TREEMODEL1
```

| _NodeID_ | _Parent_ | _Mean_ | _NodeName_ | _PBLower0_ | _PBUpper0_ |
|---|---|---|---|---|---|
| 0.0 | -1.0 | 32774.855140 | MPG_City | NaN | NaN |
| 1.0 | 0.0 | 22875.341584 | MSRP | 20.0 | 60.0 |
| 2.0 | 0.0 | 41623.092920 | MSRP | 10.0 | 20.0 |

In the preceding example, the decision tree model is saved to the CAS table treeModel1. This table is stored on the CAS server. You must use the fetch or head method to download the table to the Python client. The tree model table contains three observations, one for each node in the tree, including the root node. We fetch information only from the tree model table such as the unique IDs of the nodes and parents (_NodeID_ and _Parent_), the local sample means of the dependent variable (_Mean_), the splitting variable (_NodeName_), and the splitting points (_PBLower0_ and _PBUpper0_). The tree model table treeModel1 also contains other useful information such as the size of the node, the splitting criterion, and so on.

We can read about how the root node is split from the preceding table. The value of the _NodeName_ column in the first row shows that the root node is split by MPG_City, and the values of the _PBLower0_ and _PBUpper0_ columns show us that Node 1 contains the observations with MPG_City in (20,60], and Node 2 contains the observations with MPG_City in [10,20]. Note that in the CAS tree models, the splitting points such as MPG_City = 20 in this case are assigned to the child node with smaller values of MPG_City.

Based on this information, a tree structure follows for the first decision tree example:

![](img/69849ce92238e837aae657650debea64_309_0.png)

The splitting criteria of the CAS decision tree model are listed in the following table:

| Parameter | Description |
|---|---|
| crit = 'ftest' | Uses the p-values of F test to select the best split. |
| crit = 'variance' | Uses the best split that produces the largest reduction of sum of squared errors. For regression trees, the sum of squared error is equivalent to the variance of the data. |
| crit = 'chaid' | Uses adjusted significance testing (Bonferroni testing) to select the best split. |

Pruning a tree model is a necessary step to avoid overfitting when you use the regression tree model to score new data (validation data). In the preceding example, we grow only the simplest tree structure, so there is no need to prune it back. If you have created a deeper tree and you have validation data, you can use the dtreePrune action to prune a given tree model.

```
data2 = conn.CASTable('your_validation_data')
output2 = conn.CASTable('pruned_tree')
data2.dtreePrune(modelTable=output1, casout=output2)
```

The last step for completing a regression tree model is to use the pruned tree model to score your data. This is done by the dtreeScore action.

```
data2.dtreeScore(modelTable=output2)
```

## Conclusion

In this chapter, we first introduced the linear regression model and discussed some best practices to improve the modeling fitting of a linear regression. Then we introduced the generalized linear model that is available in the regression action set and the actions in the decisiontree action set to build a regression tree model. For more information on these see the following references.

- [1] Neter, John, et al. 1996. Applied Linear Statistical Models. Vol. 4. Chicago: Irwin.
- [2] McCullagh, Peter, and John A. Nelder. 1989. Generalized Linear Models. Vol. 37. CRC Press.

## Chapter 9: Modeling Categorical Variables

- Logistic Regression
- Decision Trees
- Gradient Boosting, Forests, and Neural Networks
- Conclusion

In Chapter 8, we introduced linear regressions, generalized linear models and regression trees for modeling continuous response variables. In this chapter, we focus on applications in which the response variable is categorical, such as organic food that is purchased in a supermarket (Bought, Not), blood pressure status (High, Normal, Low), and credit card application status (Accepted, Rejected). Logistic regressions and decision trees are introduced in the first two sections for a binary response variable, which is a response variable with only two qualitative outcomes. In the last section, we introduce random forests, gradient boosting trees, and neural networks, which can fit a categorical response variable with more than two distinct outcomes.

We continue to use the Organics data set for this chapter. Again, we assume that a CAS server is already set up and the data sets have been loaded to the CAS server

```
In [1]: organics.tableinfo()
Out[1]:
[TableInfo]
```

| Name | Rows | Columns | Encoding | CreateTimeFormatted | ModTimeFormatted | JavaCharSet | CreateTime | ModTime |
|---|---|---|---|---|---|---|---|---|
| ORGANICS | 1688948 | 36 | utf-8 | 09Nov2016:10:32:06 | 09Nov2016:10:32:06 | UTF8 | 1.794307e+09 | 1.794307e+09 |

## Logistic Regression

Similar to the linear regression models introduced in Chapter 8, logistic regression uses the linear combination of one or more predictors to build a predictive model for the response outcomes. Unlike linear regressions, the prediction of interest in a logistic regression is not a continuous outcome with a range from negative to positive infinity. Instead, we are interested in predicting the probabilities of the outcome levels of the response variable. Examples are the probability of buying or not buying organic food from a supermarket or the probability of a credit card application that is accepted or rejected. For a binary response variable, the two distinct outcome levels are usually called the event level and the non-event level.

$P_{event} + P_{non-event} = 1$

We simply need to predict $P_{event}$, the event probability for the response variable, which always takes values in [0, 1]. Logistic regression originates from the logistic transformation, which maps a continuous input from $(-\infty, \infty)$ to an output between 0 and 1.

$f(x) = \frac{1}{1 + e^{-k(x-x_0)}}$

![](img/69849ce92238e837aae657650debea64_312_0.png)

Similarly, a logistic regression model uses the logistic transformation to link the linear combination of one or more predictors to the probability of event level as follows:

$$P_{event} = \frac{1}{1 + e^{-t}}$$

where t is a linear combination of the predictors:

$$t = a + b_1 x_1 + b_2 x_2 + ... + b_K x_K$$

The inverse form of the transformation also indicates that a logistic regression is a non-linear model:

$$G(P_{event}) = log\left(\frac{P_{event}}{1 - P_{event}}\right) = a + b_1 x_1 + b_2 x_2 + ... + b_K x_K$$

where the function G(P_event) is often called the logit link function. The ratio P_event / (1 - P_event) is also known as the odds ratio. When a logit link function is used, we assume that the predictors have a linear relationship with the log of the odds ratio. Logistic regression can be extended by using other link functions as well, such as probit, cloglog, and negative cloglog.

Logistic regression models are available in the regression action set. First, you must load the action set.

```
In [2]: conn.loadactionset('regression')
```

Now let's build a simple logistic regression for the Organics data to predict whether consumers would like to buy organic food. The response variable in this data is called TargetBuy.

```
In [2]: organics.logistic(
    ...:     target = 'TargetBuy',
    ...:     inputs = ['DemAge', 'Purchase_3mon',
    ...:             'Purchase_6mon']
    ...:     )
```

NOTE: Convergence criterion (GCONV=1E-8) satisfied.

```
Out[2]:
[ModelInfo]
Model Information
```
