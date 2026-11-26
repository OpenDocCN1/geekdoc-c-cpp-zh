```
...: modelli.output.casout = result1
...: modelli.output.copyvars = 'all'
...: del modelli.display
...: modelli()
```

The logistic action generates one more result tables when a casout table is created. This table contains basic information about the casout table such as the name, the library, and the dimensions of the table.

```
[OutputCasTables]
casLib Name
Label Rows Columns \\
0 CASUSERHDFS(username) predicted 1688948 37
casTable
0 CASTable('predicted', caslib='CASUSE...
```

You can print out the column names of the output table to see what new columns have been added. By default, the logistic action creates a new column _PRED_ for the estimated event probability.

```
In [7]: result1.columns
Out[7]:
Index(( '_PRED_', 'ID', 'DemAffl1', 'DemAge', 'DemGender',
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

You can use the data summary actions in the simple action set to look at the model output. For example, let's compare the average predicted