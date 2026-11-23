The output from this code is as follows:

```
0:red
1:green
2:blue
```

You can force only the property name or index to be returned from `next()` by passing a second argument, true, into the `Iterator` constructor, as shown here:

```
var iterator = new Iterator(colors, true);
```

With the second argument passed, each call to `next()` will return only the index of the value instead of an array containing both the index and the value.

> It's possible to create your own iterators for custom types by defining the special method `__iterator__()`, which must return an object that has a `next()` method. This method will be called when an instance of your custom type is passed as an argument to the `Iterator` constructor.

# Array Comprehensions

Array comprehensions are a way to initialize an array with specific values meeting certain criteria. This feature, introduced in Harmony, is a popular language construct in Python. The basic form of array comprehensions in JavaScript is as follows:

```
array = [ value for each (variable in values) condition ];
```

The value is the actual value to be included in the final array. This value is based on all the values in the values array. The `for each` construct loops over each value in `values` and stores the value in `variable`. If the optional `condition` is met, then `value` is added to the resulting array. Here is an example:

```
//original array
var numbers = [0,1,2,3,4,5,6,7,8,9,10];

//just copy all items into a new array
var duplicate = [i for each (i in numbers)];

//get just the even numbers
var evens = [i for each (i in numbers) if (i % 2 == 0)];

//multiply every value by 2
var doubled = [i*2 for each (i in numbers)];

//multiply just odd numbers by 3
var tripledOdds = [i*3 for each (i in numbers) if (i % 2 > 0)];
```