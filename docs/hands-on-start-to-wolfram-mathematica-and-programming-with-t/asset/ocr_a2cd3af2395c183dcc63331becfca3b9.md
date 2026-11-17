Rather than querying individual states, a broader input can be given to create a list of all US states. The output displays only the first 10 states in the list to save screen space.

```
EntityList[SemanticInterpretation["All US states"]][[1 ;; 10]]
```

```
{ {Alabama, United States}, {Alaska, United States},
{Arizona, United States}, {Arkansas, United States},
{California, United States}, {Colorado, United States},
{Connecticut, United States}, {Delaware, United States},
{District of Columbia, United States}, {Florida, United States} }
```

Table can also be used with Entity and EntityValue. Starting with a list of all US states, a list is created that displays the name and then the total voting rate. This new list can be sorted and stored as a variable; variables can store any expressions, including Entity representations of data.

```
votingData =
SortBy[Table[{state, EntityValue[state, "TotalVotingRate"]},
{state, EntityList[SemanticInterpretation["All US states"]]}], Last];
```

```
votingData[[1 ;; 10]]
```

```
{ { {Hawaii, United States}, 46.8%}, {{ Texas, United States}, 48.8%},
{ { Utah, United States}, 50.5%}, {{ California, United States}, 51.2%},
{ { New York, United States}, 51.5%}, {{ Arkansas, United States}, 51.8%},
{ { Nevada, United States}, 52.8%}, {{ West Virginia, United States}, 53.1%},
{ { Arizona, United States}, 53.3%}, {{ Tennessee, United States}, 53.6%} }
```