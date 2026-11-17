```
filter[x_] := 10^11 <= QuantityMagnitude[CountryData[x, "GDP"]] <= 10^12
listOfCountries = Select[CountryData[All], filter];
results = Table[
Tooltip[{CountryData[i, "Population"], CountryData[i, "CellularPhones"]}, i],
{i, listOfCountries}];
ListPlot[results, PlotRange -> All, ImageSize -> 300]
```

![](bbox=[0.156, 0.235, 0.65, 0.435])

# Creating Tables with Curated Data

Mathematica's TraditionalForm displays multidimensional lists in a two-dimensional layout automatically, which is usually the desired output.

```
TraditionalForm[{{{1, 2, 3}, {4, 5, 6}}, {{7, 8, 9}, {10, 11, 12}}, {{13, 14, 15}, {16, 17, 18}}}]
```

| {1, 2, 3} | {4, 5, 6} |
|---|---|
| {7, 8, 9} | {10, 11, 12} |
| {13, 14, 15} | {16, 17, 18} |

**TableForm** can be used to visualize the rows and columns of a dataset, but **TraditionalForm** is a better way to visualize lists with more of a nested structure.