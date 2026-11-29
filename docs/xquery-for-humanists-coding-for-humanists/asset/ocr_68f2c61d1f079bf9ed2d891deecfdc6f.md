```
"eastern": ["China", "Russia", "Japan"],
"western": ["Mexico", "Canada", "United States"]
}
```

Another useful function is array:flatten (), which takes an array and flattens it out in a way analogous to how flattening works in sequences. So another approach to the problem above would be to create an array with two sub-arrays of Eastern and Western countries, and then just flatten them out into a single sequence.

```
xquery version "3.1";

array:flatten (
[
["China", "Russia", "Japan"],
["Mexico", "Canada", "United States"]
]
)
```

Among the many other functions that you can use to work with maps and arrays are functions that allow you to add and remove entries and members. If we have an array of countries and want to add one more, we can use array:append (): array:append (["China", "Russia", "Japan", "Indonesia"]. This produces an array with, as expected, "Indonesia" added to the end: ["China", "Russia", "Japan", "Indonesia"]. There is also a function to add another key to a map: map:put (). To add our new array to the "eastern" key in our map, we'd use this expression:

```
xquery version "3.1";

let $countries :=
map {
"eastern": ["China", "Russia", "Japan"],
"western": ["Mexico", "Canada", "United States"]
```