```
listOfAllCountries = CountryData[All];
countryList = Table[{i, CountryData[i, "Population"], CountryData[i, "LandArea"]},
    {i, listOfAllCountries}];
Short[countryList]
```

```
{{Afghanistan, 35 623 235 people, 652 230. km^2},
{Albania, 3 248 655 people, 27 398. km^2},
{Algeria, 37 473 690 people, 2.38174 x 10^6 km^2},
<<234>>,{Yemen, 27 162 547 people, 527 968. km^2},
{Zambia, 14 767 550 people, 743 398. km^2},
{Zimbabwe, 13 665 123 people, 386 847. km^2}}
```

A third argument can be passed to the **CountryData** command to determine the units of measurement for population and land area.

```
CountryData["Afghanistan", "Population", "Units"]
```

People

```
CountryData["Afghanistan", "LandArea", "Units"]
```

SquareKilometers

In this particular example, it is desirable to represent population density in terms of number of people per acre, not number of people per square kilometer. The **UnitConvert** command can be used to find a suitable conversion factor from square kilometers to acres.

```
UnitConvert[Quantity[1, "Kilometers"^2], "Acres"] // N
```

247.104 acres

> The // allows a command to be applied to a result before it is displayed. The preceding example uses // to return a numeric approximation and is equivalent to wrapping the **N** command around the **UnitConvert** statement.