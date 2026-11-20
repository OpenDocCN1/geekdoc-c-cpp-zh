```
romanNumerals.set(2, 'II').set(3, 'III').set(4, 'IV').set(5, 'V')
=> ; << Map { 1 => 'I', 2 => 'II', 3 => 'III', 4
=> 'IV', 5 => 'V' }
```

# Map Methods

A map is a bit like a dictionary where you can look up a value based on the key. To look up a value, we can use the get() method:

```
romanNumerals.get(4);
<< 'IV'
```

The has() method can be used to check if a particular key is in a map. This returns a boolean value of true or false:

```
romanNumerals.has(5);
<< true

romanNumerals.has(10);
<< false
```

A map can be created with multiple values by using a nested array as a parameter:

```
const heroes = new Map([
['Clark Kent', 'Superman'],
['Bruce Wayne', 'Batman']
]);
```

The number of key and value pairs in a map can be found by querying the size property: