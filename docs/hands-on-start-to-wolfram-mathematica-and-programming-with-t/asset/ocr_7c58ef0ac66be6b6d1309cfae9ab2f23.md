```
data = Cases[Table[{country, CountryData[country, "CellularPhones"] / CountryData[country, "Population"]}, {country, CountryData["SouthAmerica"]}], {__, Quantity}];
BarChart[data[[All, 2]], ChartLabels -> data[[All, 1]], BarOrigin -> Left]
```

![](bbox=[0.11, 0.21, 0.69, 0.44])

# # Major Categories of Curated Data

Curated data commands fall into major categories like computational finance data, mathematical data, geographic data, scientific data, technical data and linguistic data. Specific commands have names like CountryData and ChemicalData.

> > Remember, you can use the ? operator to find command names, and the * symbol can be used for wild card searches. Evaluating ?*Data will return a list of curated data commands.

# ## Computational Finance Data

Many curated datasets provide data that does not change or does not change rapidly; some examples are historical information, which does not change, or the population of a country, which may only be assessed on a decennial basis or other schedule when a census is undertaken. Financial data, on the other hand, updates much more frequently.