package. You can also replace the group option with the stack option to generate a stacked bar chart instead of a grouped bar chart.

The crosstab action can do more than frequency counts. Similar to the topk action, the crosstab action can be used to specify an aggregation variable for each cell in the two-way table and to specify the type of aggregation. The following example shows how you can compute the total recent three-month sales amounts for the same two-way frequency table that is shown in the preceding example:

```
In [22]: result = organics.crosstab(row='DemAgeGroup',
col='DemGender',
			weight='purchase_3mon',
aggregators='sum')
...: df = result['Crosstab']
...: labels = {k: v.label for k, v in
df.colinfo.items() if v.label}
...: df = df.rename(columns = labels)
...: df
```

| DemAgeGroup | F | M | U |
|---|---|---|---|
| 0 middle | 5.227447e+08 | 2.452811e+08 | 1.742326e+08 |
| 1 senior | 2.643612e+08 | 1.362322e+08 | 1.052163e+08 |
| 2 unknown | 5.878180e+07 | 2.866586e+07 | 2.143959e+07 |
| 3 young | 3.127620e+07 | 9.675101e+06 | 6.640414e+06 |

The results show that the female customers within the middle age group make the largest contribution in terms of purchase amount. Another difference between the crosstab action and the SAS FREQ procedure is that the crosstab action supports binning of numeric variables.

```
In [23]: result = organics.crosstab(row='DemAgeGroup',
	col='purchase_3mon', colnbins=4,
chisq=True)
...: df = result['Crosstab']
...: labels = {k: v.label for k, v in
df.colinfo.items() if v.label}
...: df = df.rename(columns = labels)
...: df
```

| DemAgeGroup | ( 500, 700 ] | ( 700, 900 ] | ( 900, 1100 ] \\ |
|---|---|---|---|
| 0 middle | 1.0 | 157358.0 | 833045.0 |
| 1 senior | 0.0 | 84901.0 | 446820.0 |