```
In [12]: output3.head(10)
Out[12]:
Selected Rows from Table PREDICTED
```

| | _DT_PredName_ | _DT_PredP_ | _DT_PredLevel_ | _LeafID_ | _Miss1 |
|---|---|---|---|---|---|
| 0 | No | 0.840345 | 0.0 | 8.0 | 1 |
| 1 | No | 0.667749 | 0.0 | 9.0 | ( |
| 2 | No | 0.840345 | 0.0 | 8.0 | ( |
| 3 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 4 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 5 | No | 0.559701 | 0.0 | 11.0 | 1 |
| 6 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 7 | No | 0.840345 | 0.0 | 8.0 | 1 |
| 8 | No | 0.667749 | 0.0 | 9.0 | ( |
| 9 | No | 0.923686 | 0.0 | 7.0 | ( |

| | _NumNodes_ | _NodeList0_ | _NodeList1_ | _NodeList2_ | _NodeLi |
|---|---|---|---|---|---|
| 0 | 4.0 | 0.0 | 1.0 | 3.0 | |
| 1 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 2 | 4.0 | 0.0 | 1.0 | 3.0 | |
| 3 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 4 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 5 | 4.0 | 0.0 | 2.0 | 5.0 | |
| 6 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 7 | 4.0 | 0.0 | 1.0 | 3.0 | |
| 8 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 9 | 4.0 | 0.0 | 1.0 | 3.0 | |

The following table summarizes the columns that are generated as output by a dtreescore action.

| Output Column | Description |
|---|---|
| _DT_PredName_ | The predicted value, which is the most frequent level of the leaf that the observation is assigned to. |
| _DT_PredP_ | The predicted probability, which is equal to the sample frequency of the predicted value in the leaf that the observation is assigned to. |