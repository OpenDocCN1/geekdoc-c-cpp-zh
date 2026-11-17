In the preceding variable definition, the program returned population plus land area for each country as a new fourth element in the list. In the user-defined function, the list can be any expression; the function will add the second and third elements regardless of their value. That makes the program useful, since it can be referenced in other examples for this general type of list creation.

```
addSecondThird[x_] :=
Table[
Flatten[
{country[[1 ;; 3]],
(QuantityMagnitude[country[[2]]] + QuantityMagnitude[country[[3]]])},
{country, x}]
]
```

Once this program is defined, it can be run just like any other Wolfram Language function. The following example repeats the above calculation but uses the function to run the calculation with a dataset. The output is identical to the preceding in terms of dimensions but obviously not content.

Recall that the original dataset is a list of country name, population and land area for each country in the world. The Part command is used to show the first three elements to preview the dataset without printing its entire contents.

```
countryList[[1 ;; 3]]
{{{Afghanistan}, 35623235 people, 652230. km^2},
{{Albania}, 3248655 people, 27398. km^2},
{{Algeria}, 37473690 people, 2.38174 x 10^6 km^2}}}
```

The user-defined function can now take this dataset as input and will add the second and third columns for each country. As before, the Part command is only used to preview the output; the program completes the operation on all the countries in the list.

```
addSecondThird[countryList[[1 ;; 3]]]
{{{Afghanistan}, 35623235 people, 652230. km^2, 3.62755 x 10^7},
{{Albania}, 3248655 people, 27398. km^2, 3.27605 x 10^6},
{{Algeria}, 37473690 people, 2.38174 x 10^6 km^2, 3.98554 x 10^7}}
```