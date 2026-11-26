| 0 | 3.0 | 2.0 | 6.0 |
| 1 | 5.0 | 3.0 | 7.0 |
| 2 | 3.0 | 3.0 | 6.0 |
| 3 | 3.0 | 2.0 | 6.0 |
| 4 | 3.0 | 2.0 | 4.0 |
| 5 | 3.0 | 2.0 | 5.0 |
| 6 | 3.0 | 2.0 | 5.0 |
| 7 | 3.0 | 2.0 | 5.0 |
| 8 | 4.0 | 3.0 | 7.0 |
| 9 | 4.0 | 3.0 | 6.0 |

| | BIN_purchase_9mon |
| 0 | 9.0 |
| 1 | 14.0 |
| 2 | 11.0 |
| 3 | 10.0 |
| 4 | 10.0 |
| 5 | 9.0 |
| 6 | 8.0 |
| 7 | 10.0 |
| 8 | 12.0 |
| 9 | 12.0 |

The binning action supports three types of binning techniques as follows:

| Technique | Description |
|---|---|
| Bucket | Equal-width binning. Each bin has the same width. |
| Cutpts | Creates bins according to the user-specified cutpoints. |
| Quantile | Equal-frequency binning. Each bin has approximately the sam number of observations. |

The following example shows how to perform a quantile binning of four purchase amount columns. Also, it uses the copyallvars flag to pass all columns from the input table to the casout table.

```
In [5]: out_data2 = s.CASTable('binnedData2',
replace=True)
...: result = organics.binning(
...:     inputs = ['purchase_3mon', 'purchase_6mon',
```