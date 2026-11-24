```
abstype sequence *
with
...
seqDisplay :: (sequence *) -> [*]
showsequence :: (* -> [char]) -> sequence * -> [char]

sequence * == [*]

...
seqDisplay s = s
...

showsequence f s = foldr ((++) . f) [] s
```

Notice that it is not possible to take the following approach:

```
showsequence f s = s
```

It is necessary to apply the dummy function to _every_ component of the data structure. However, the definition for seqDisplay is perfectly acceptable because seqDisplay is not a _show_ function.

# Exercise 7.5

Assuming that the underlying type for an abstract date type is a three number tuple (day, month, year), provide functions to display the day and month in US format (month, day), UK format (day, month) and to display the month as a string such as "Jan" or "Feb". This exercise demonstrates that "showing" an abstract type is rather arbitrary. More often than not, what is needed is to show some property of the type:

```
abstype date
with
makeDate :: (num,num,num) -> date
...
displayUK :: date -> (num,num)
displayUS :: date -> (num,num)
displayMonth :: date -> [char]
```

```
date = (num,num,num)

displayUK (day, month, year) = (month, day)
displayUS (day, month, year) = (day, month)
displayMonth (day, month, year)
 = ["Jan","Feb","March","April","May","June",
   "July","Aug","Sept","Oct","Nov","Dec"] ! (month - 1)
|| remember list indexing starts at 0
```