| Method | Description |
|---|---|
| toString() | Return a String value representing this array as a comma-separated list. |
| sort(Object) | Modify this array by sorting it, treating the Object argument as a function that specifies sort order (see text). |
| splice(Number, 0, any type) | Modify this array by adding the third argument as an element at the index given by the first argument, shifting elements up one index to make room for the new element. |
| splice(Number, Number) | Modify this array by removing a number of elements specified by the second argument (a positive integer), starting with the index specified by the first element, and shifting elements down to take the place of those elements removed. Returns an array of the elements removed. |
| push(any type) | Modify this array by appending an element having the given argument value. Returns 1 length value for modified array. |
| pop() | Modify this array by removing its last element (the element at index Length–1). Returns the value of the element removed. |
| shift() | Modify this array by removing its first element (the element at index 0) and shifting all remaining elements down one index. Returns the value of the element removed. |

a positive value indicates that the second should come before the first, and 0 indicates that the elements can be in either order (for sorting purposes, they are equivalent). For example, in the program in Figure 4.17, the return value will be positive if the first argument is greater than the second and negative if the first is less than the second. This will result in an array of Number values being sorted into ascending order, as shown. Also notice that the argument to sort() can be a function expression rather than the name of a function declared elsewhere.

```
// ArrayMethods.js
var numArray = [1,3,8,4,9,7,6,2,5];

// Sort in ascending order
numArray.sort(
    function compare (first, second) {
        return first - second;
    }
);
// numArray.toString(); 1,2,3,4,5,6,7,8,9

numArray.splice(2, 0, 2,5);
// numArray.toString(); 1,2,2,5,3,4,5,6,7,8,9

// output of following: 5,6,7
window.alert(numArray.splice(5,3).toString());
// numArray.toString(); 1,2,2,5,3,4,8,9
window.alert(numArray.toString());
```

# FIGURE 4.17 Program illustrating use of several of the methods inherited by array objects.