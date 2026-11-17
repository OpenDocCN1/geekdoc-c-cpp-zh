# # Using Parallel Commands in Larger Programs

Other chapters have outlined how to create custom functions to help with common tasks. The following example is a short program with two inputs: a dataset and an integer that specifies a maximum polynomial degree. The main structure of the program consists of two Table statements. The first statement calculates a list of polynomial fits of varying degree for a specified dataset, and the second statement creates a plot of the raw data and the fitted curve, and displays r^2 values for each plot's corresponding polynomial fit.

```
dataFitApp[data_, polydegree_] :=
(
    fits = Table[LinearModelFit[data, Table[x^j, {j, 0, i}], x],
    {i, 1, polydegree}];
    Table[
    Show[ListPlot[data, PlotStyle -> PointSize[Medium]],
    Plot[fits[[i]]["BestFit"], {x, 0, 100}, PlotStyle -> Red],
    PlotLabel -> "degree " <> ToString[i] <> " polynomial" <> "\n" <> "r^2: " <>
    ToString[fits[[i]]["RSquared"]]],
    {i, polydegree}]
)
```

Next a dataset is created for use with the program. The built-in CountryData function is used to return a list of GDP values for a certain country, based on a specific data range. This example collects GDP information for Sweden from 1970 to 2010.

```
data1 =
QuantityMagnitude[Normal[CountryData["Sweden", {{"GDP"}, {1970, 2010}}]][[All, 2]]];
data1[[1 ;; 10]]
```

```
{3.54416 x 10^10, 3.8674 x 10^10, 4.55473 x 10^10, 5.52717 x 10^10, 6.14191 x 10^10,
7.71176 x 10^10, 8.31435 x 10^10, 8.78938 x 10^10, 9.7175 x 10^10, 1.148 x 10^11}
```

> The purpose of the Normal function might not be immediately obvious. Mathematica uses a special object for time series data that automatically summarizes the data. This is very useful for display purposes on the screen, but with variable assignment, Normal can be used to extract and store the actual data rather than the summary. QuantityMagnitude is used to discard the units and extract the values.