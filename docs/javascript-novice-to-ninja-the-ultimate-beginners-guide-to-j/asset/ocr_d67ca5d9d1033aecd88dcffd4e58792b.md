```
<< 2
4
6
8
```

# Improved Mean Function

We can use a rest parameter to improve our mean() function so it accepts any number of values:

```
function mean(...values) {
 let total = 0;
 for (const value of values) {
 total += value;
 }
 return total/values.length;
}
```

This collects all the arguments that are entered into an array called values. We can then loop over this array and add up all the values. The variable total is used to keep the running total, and the += operator is used to add the next value onto the total. At the end of the function we return the total divide by the number of arguments entered, which we find by calling the length property on the values array. Let’s see if it works:

```
mean(2,8,13,11,4,2);
<< 6.666666666666667
```

# Default Parameters

ES6 introduced a convenient way to specify default parameters for a function. These are values that will be used by the function if no arguments are provided