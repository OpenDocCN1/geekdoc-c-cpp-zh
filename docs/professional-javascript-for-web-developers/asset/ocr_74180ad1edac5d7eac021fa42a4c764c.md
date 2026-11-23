```
var morePeople = [person];
alert (people.indexOf(person)); //-1
alert (morePeople.indexOf(person)); //0
```

ArrayIndexOfExample01.htm

The indexOf() and lastIndexOf() methods make it trivial to locate specific items inside of an array and are supported in Internet Explorer 9+, Firefox 2+, Safari 3+, Opera 9.5+, and Chrome.

# Iterative Methods

ECMAScript 5 defines five iterative methods for arrays. Each of the methods accepts two arguments: a function to run on each item and an optional scope object in which to run the function (affecting the value of this). The function passed into one of these methods will receive three arguments: the array item value, the position of the item in the array, and the array object itself. Depending on the method, the results of this function's execution may or may not affect the method's return value. The iterative methods are as follows:

+   every() — Runs the given function on every item in the array and returns true if the function returns true for every item.

+   filter() — Runs the given function on every item in the array and returns an array of all items for which the function returns true.

+   forEach() — Runs the given function on every item in the array. This method has no return value.

+   map() — Runs the given function on every item in the array and returns the result of each function call in an array.

+   some() — Runs the given function on every item in the array and returns true if the function returns true for any one item.

These methods do not change the values contained in the array.

Of these methods, the two most similar are every() and some(), which both query the array for items matching some criteria. For every(), the passed-in function must return true for every item in order for the method to return true; otherwise, it returns false. The some() method, on the other hand, returns true if even one of the items causes the passed-in function to return true. Here is an example:

```
var numbers = [1,2,3,4,5,4,3,2,1];
var everyResult = numbers.every(function(item, index, array){
return (item > 2);
});
alert(everyResult); //false
var someResult = numbers.some(function(item, index, array){
```