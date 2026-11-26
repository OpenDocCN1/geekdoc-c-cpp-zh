```
'purchase_9mon', 'purchase_12mon']],
...:     tech = 'Quantile',
...:     casout = out_data2,
...:     copyallvars = True,
...:     nbinsarray = [4, 4, 4, 4]
...: )
...: out_data2.columns
```

```
Out[5]:
Index([ 'ID', 'DemAffl', 'DemAge', 'DemGender',
    'DemHomeowner',
    'DemAgeGroup', 'DemCluster', 'DemReg', 'DemTVReg',
    'DemFlag1',
    'DemFlag2', 'DemFlag3', 'DemFlag4', 'DemFlag5',
    'DemFlag6',
    'DemFlag7', 'DemFlag8', 'PromClass', 'PromTime',
    'TargetBuy',
    'Bought_Beverages', 'Bought_Bakery',
    'Bought_Canned',
    'Bought_Dairy', 'Bought_Baking', 'Bought_Frozen',
    'Bought_Meat', 'Bought_Fruits',
    'Bought_Vegetables',
    'Bought_Cleaners', 'Bought_PaperGoods',
    'Bought_Others',
    'purchase_3mon', 'purchase_6mon', 'purchase_9mon',
    'purchase_12mon', 'BIN_purchase_12mon',
    'BIN_purchase_3mon',
    'BIN_purchase_6mon', 'BIN_purchase_9mon']),
 dtype='object')
```

You can get some idea about the binned data using the data exploration actions that were introduced previously. For example, you can generate a cross tabulation of two binned purchase amount columns.

```
In [6]: out_data2.crosstab(row='bin_purchase_3mon',
             col='bin_purchase_12mon')
```

```
Out[6]:
[Crosstab]
 BIN_purchase_3mon  Col1    Col2    Col3    Col4
 0       1  203175.0 117851.0 70718.0 30483.0
 1       2  117668.0 124401.0 109169.0 70929.0
```