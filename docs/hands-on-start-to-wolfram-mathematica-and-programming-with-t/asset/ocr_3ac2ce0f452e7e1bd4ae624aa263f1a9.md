This is looking more interesting! Swapping different properties into the series of commands above is simple enough, but luckily, there is an incredibly easy way to do this interactively in Mathematica by adding a single command into the mix. **Manipulate** can be used to create an interactive model from any expression by introducing some parameters; in turn, Mathematica will create an interactive model that shows the result of manipulating those parameters, giving users immediate, real-time feedback.

```
Manipulate[
 plotFn[Table[Tooltip[{CountryData[i, "LifeExpectancy"], CountryData[i, prop]},
 CountryData[i, "Name"]], {i, CountryData[All]}],
 AxesLabel -> {"Life Expectancy", prop}],
 {prop, {"InfantMortalityFraction", "GDP", "LiteracyFraction"}},
 {{plotFn, ListLogLogPlot}, {ListPlot, ListLogPlot, ListLogLogPlot}},
 SaveDefinitions -> True]
```

![](bbox=[0.11, 0.4, 0.61, 0.68])

Only a few commands are needed to create a user interface that reads in data for all countries around the world, plots life expectancy against a user-chosen property and allows the user to toggle between three different types of plots for trend-spotting—not bad for a single expression!

This example demonstrates the power and flexibility that is the essence of Mathematica. It is easy to start with something simple, iteratively (and interactively) layer on more commands quickly and easily explore open-ended topics. Mathematica is unique in this regard, thanks to its principles of automation and integration, which means that things just work, providing users with more time for deeper analysis or to ask more probing questions.