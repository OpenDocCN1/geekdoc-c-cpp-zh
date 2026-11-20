# Looping Over Sets

Sets are **enumerable**, which means they have methods that allow you to loop over each value in the set. The loop will iterate over each value in the _same order they were added to the set_. To demonstrate this, we will use the set of letters that we created earlier:

```
const letters = new Set('hello');
```

We can iterate over each value in the set using a for-of loop, like so:

```
for(const letter of letters) {
  console.log(letter);
}
<< h
e
l
o
```

Note that weak sets are **non-enumerable**, so it's not possible to loop over them in this way.

# Looping Over Maps

Maps are also enumerable, so it's also possible to loop over a map in a similar way to a set. The loop will iterate over each key-value pair in the same order as they were added to the map. For example let's use the romanNumerals map that we created earlier:

```
const romanNumerals = new Map();
romanNumerals.set(1, 'I').set(2, 'II').set(3, 'III').set(4, 'IV')
  .set(5, 'V');
romanNumerals
<< Map { 1 => 'I', 2 => 'II', 3 => 'III', 4
```