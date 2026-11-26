```
...: tree1.inputs = ['DemGender']
...: tree1.casout = output1
...: tree1()
...:
```

```
Out[2]:
```

```
[ModelInfo]
```

# Decision Tree for ORGANICS

| | Descr | Value |
|---|---|---|
| 0 | Number of Tree Nodes | 5.000000e+00 |
| 1 | Max Number of Branches | 2.000000e+00 |
| 2 | Number of Levels | 3.000000e+00 |
| 3 | Number of Leaves | 3.000000e+00 |
| 4 | Number of Bins | 2.000000e+01 |
| 5 | Minimum Size of Leaves | 3.236840e+05 |
| 6 | Maximum Size of Leaves | 9.233240e+05 |
| 7 | Number of Variables | 1.000000e+00 |
| 8 | Confidence Level for Pruning | 2.500000e-01 |
| 9 | Number of Observations Used | 1.688948e+06 |
| 10 | Misclassification Error (%) | 2.477163e+01 |

```
[OutputCasTables]
```

| | casLib | Name | Rows | Columns |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | treeModell | 5 | 24 |

```
0 CASTable('treeModell', caslib='CASUS...
```

The dtree train action trains a decision tree model and saves it to the casout table treemodel1. The action also generates a model information table (ModelInfo) that contains basic descriptions of the trained decision tree model. Note that ModelInfo is stored at the local Python client and contains only basic information about the tree model, whereas the treemodel1 table is a CAS table that is stored on the CAS server. Let's look at what is included in the tree model output:

```
In [3]: output1.columns
Out[3]:
Index(( '_Target_', '_NumTargetLevel_', '_TargetValL_',
'_TargetVal0_', '_TargetVal1_', '_CI0_', '_CI1_',
```