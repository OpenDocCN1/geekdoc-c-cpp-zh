Similarly to the approach in Chapter 20: Data Filtering and Manipulation, a filter is used to find states that have fewer than 3,000 crimes per 100,000 people per year and ignore states that do not meet this criterion.

```
statePopAndEduSpending =
Table[{
    statePopulations[[i, 1]],
    statePopulations[[i, 2]],
    stateEduSpending[[i, 2]]},
    {i, 1, 50, 1}];
statePopAndEduSpending = SortBy[statePopAndEduSpending, First];
```

```
lowCrimesFilter[x_] :=
WolframAlpha["x[[1]] << " (US state)",
    {{"StateCrimeInformation:CrimeData", 1}, "ComputableData"},
    TimeConstraint -> 300][[1, 2, 1]] < 3000;
lowCrimeStates = Select[statePopAndEduSpending, lowCrimesFilter];
```

> The preceding example returns units that make use of the Quantity command. The statement of [[1, 2, 1]] returns the first element in the list (which deletes empty data), then the second element in the list (which is the Quantity function with a numeric value and a unit of crimes per person) and then the first element (which is the numeric value of the crimes per person but not the unit).

The variable lowCrimeStates is used above to store this new list, to eliminate the need for redundant downloads of this dataset. The Dimensions command shows that 23 states fall into this low crime rate category.

```
lowCrimeStates[[1 ;; 5]]
```

```
{{{Colorado, 5.457 x 10^6, 8.63400 x 10^9},
{Connecticut, 3.591 x 10^6, 9.10700 x 10^9} {{Idaho, 1.655 x 10^6, $2.078 x 10^9},
{Illinois, 1.286 x 10^7, $2.68700 x 10^10} {{Iowa, 3.124 x 10^6, $5.51400 x 10^9}}}
```