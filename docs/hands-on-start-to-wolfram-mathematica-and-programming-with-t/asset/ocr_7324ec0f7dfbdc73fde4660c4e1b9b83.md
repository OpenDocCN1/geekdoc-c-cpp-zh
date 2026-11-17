```
data = Table[Tooltip[{CountryData[i, "LifeExpectancy"], CountryData[i, "GDP"]},
CountryData[i, "Name"]], {i, CountryData[]}];
ListLogLogPlot[data, AxesLabel -> {"Life Expectancy", "GDP"}]
```

![](bbox=[0.15, 0.17, 0.6, 0.32])

You may have noticed that we had already defined the variable data in the beginning of this section. When the preceding command is evaluated, the old definition of data is discarded and the new definition is assigned. For these examples, this redefinition is fine, but sometimes it is better practice to define unique variable names as they are needed, instead of recycling existing ones. Defining, redefining and clearing variables is covered in more detail in Chapter 6: Fundamentals of the Wolfram Language.

The data is clustered, but no clear pattern stands out. With the same series of commands, it is easy to explore a different hypothesis. Instead of looking at the relationship between GDP and life expectancy, perhaps the infant mortality fraction has a more direct relationship with life expectancy.

```
data =
Table[
Tooltip[{CountryData[i, "LifeExpectancy"], CountryData[i, "InfantMortalityFraction"]},
CountryData[i, "Name"]], {i, CountryData[]}];
ListLogLogPlot[data, AxesLabel -> {"Life Expectancy", "Infant Mortality Fraction"}]
```

![](bbox=[0.15, 0.71, 0.6, 0.86])