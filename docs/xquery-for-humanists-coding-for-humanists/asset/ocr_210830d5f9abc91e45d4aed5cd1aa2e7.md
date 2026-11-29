Let's stay a little closer to earth, however, by improving our “countries” example above. By using arrays, we split the countries into two sub-arrays: those in the Eastern hemisphere and those in the Western hemisphere. However, the sub-arrays don’t have labels. How do we know which array is the Eastern hemisphere? Using a map to organize the arrays eliminates this potential pitfall.

```
map {
  "eastern-countries": ["China", "Russia", "Japan"],
  "western-countries": ["Mexico", "Canada", "United
  States"]
}
```

This map has two entries with descriptive keys for their values, the respective arrays of countries. Let’s show how we might construct this map in practice, using variables for the members of the array:

```
xquery version "3.1";

let $eastern-countries := ["China", "Russia", "Japan"]
let $western-countries := ["Mexico", "Canada", "United
States"]

let $countries :=
map {
  "eastern-countries": $eastern-countries,
  "western-countries": $western-countries
}

return $countries
```

To access data in this map, we can chain the lookup requests, using either the functional call syntax or the lookup operator syntax, or a combination of the two. To access Mexico, for instance, we might write: $countries?western-countries?1 using the lookup operators, or $countries?("western-countries")(1) using functional call syntax. You can also combine the lookup operator with the wildcard operator (*) to return both arrays: $countries?*. To get the first member of both arrays, you could write: $countries?*?1. You can also use