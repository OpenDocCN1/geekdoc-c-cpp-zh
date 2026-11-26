2       unknown       0.0       18225.0      96230.0
3       young         0.0       7835.0       42188.0

(1100, 1300]
0       1396.0
1       735.0
2       153.0
3       61.0

```
In [24]: result['ChiSq']
Out[24]:
       Statistic    DF     Value      Prob
0  Chi-Square   9.0  6.223867  0.717321
1 Likelihood Ratio Chi-Square  9.0  6.641251  0.674414
```

In this case, the row variable DemAgeGroup is a categorical variable, and the column variable purchase_3mon is numeric. The crosstab action uses equal-space binning to discretize the column variable purchase_3mon into four buckets before it computes the two-way frequency table. The p-values of the Chi-square test show that these two variables are not correlated.

Similar to the SAS FREQ procedure, the crosstab action also supports frequency tables with more than two dimensions. You must put the other dimensions into the group-by list. The next example returns a three-way frequency table as a collection of five different two-way frequency tables. For each table, you can also compute the Chi-square likelihood of homogeneity.

```
In [25]: organics.groupby='DemReg'
....: result2 = organics.crosstab(row='DemAgeGroup',
....:                    col='DemGender', chisq=True)
....: for table_name in result2:
....:     df = result2[table_name]
....:     if 'ChiSq' in table_name:
....:         print(df[df['Statistic']=='Chi-Square'])
....:
DemReg       Statistic DF     Value      Prob
Midlands     Chi-Square 6.0  2256.130597  0.0
DemReg       Statistic DF     Value      Prob
North        Chi-Square 6.0  1096.161298  1.412025e-233
```