```
<< 'Captain America'
<< 'Hawkeye'
<< 'Iron Man'
<< 'Quicksilver'
<< 'Scarlet Witch'
```

There are a few points to note in this example. Array indices start their numbering at zero, so make sure the value of the initial counter in the `for` loop also starts at zero. We want the loop to continue until it reaches the length of the array; this can be set as the variable max in the initialization part of the `for` loop, then the condition becomes `i < max`. This is preferable to using `i < avengers.length` because then the length of the avengers array would have to be calculated after every pass through the loop. This might not sound all that important, but it can make a big difference to the speed of the program when using large arrays.

ES6 introduced an improved iterator function for arrays called a `for`-of loop that uses a slightly different syntax:

```
for(const value of avengers) {
console.log(value);
}

<< 'Black Widow'
<< 'Captain America'
<< 'Hawkeye'
<< 'Iron Man'
<< 'Quicksilver'
<< 'Scarlet Witch'
```

This replaces all of the setup of a `for` loop with a variable (`value` in the example above) that represents the value of each element in the array. Note that this variable needs to be declared using `const`.