```
function sum(array, callback) {
if(callback) {
array = array.map(callback);
}
return array.reduce((a,b) => a + b );
}
```

The callback makes the function more flexible as it allows a transformation to be performed on all the numbers in the array before finding the sum. This means it can be used to find the sum of an array of numbers:

```
sum([1,2,3]); // returns 1 + 2 + 3
<< 6
```

Alternatively, we can find the sum after the numbers have been squared by adding the square() function as a callback:

```
sum([1,2,3], square); // returns 1^2 + 2^2 + 3^2
<< 14
```

The sum() function can also be used to create a mean() function that calculates the mean of an array of numbers:

```
function mean(array) {
return sum(array)/array.length;
}
mean([1,2,3];
<< 2
```