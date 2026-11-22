# When an Array Is Passed

The o() plug-in comprises three parts. The first one tests the argument id to see if it is an array, which it does by using the instanceof operator, like this:

```
if (id instanceof Array) ...
```

If it is an array then more than one object has been passed to the function, so the array tmp is declared as a local array (that can only be accessed by this instance of this function) using the var keyword, like this:

```
var tmp = []
```

Then a for() loop iterates through the array, using the integer variable j as an index pointer to each individual array element.

# Making Recursive Calls

Interestingly, the o() function is called again within each iteration, but just with the single element located at the current array index pointed to by j. This is known as a recursive function call, meaning that the function calls itself. It's a very neat way to reuse code to get a job done once you have broken it down into a more manageable chunk. The loop code looks like this:

```
for (var j = 0 ; j < id.length ; ++j) tmp.push(O(id[j] , property, value))
```

To explain how it works in this instance, one element has been extracted from an array of elements and then that element is passed back to the same function, which will then process that element and return a value back to itself. So, for example, if an array of items is passed to o(), it will be iterated through in stages, each time passing one element from the array in turn to the same function, until all elements have been processed.

Looked at from the function's receiving end, when it sees that it has received a single item (and not an array), control flow drops through to the remaining code, where that item is processed and whatever value or object is calculated is returned. Upon return from the function (back to the same function), the result of the function call is placed in the next free location in the tmp array by using the JavaScript push() function and is promptly forgotten about (since it has been dealt with), and the next element of the array is then processed.

Once all elements are done with (in other words, the value of j equals the number of items in the array, as indicated by id.length), the array tmp is returned to the calling code.

You will notice that the variables property and value are not treated as arrays, because they aren't. If the variable property has a value it should be the name of an object's property, and value will contain the value to assign to that property. These arguments are optional but can be used to give the same value to the same properties of all objects in an array. Because the function calls itself recursively, it also has to pass property and value (whether or not they have values) along with the object to be processed, otherwise if they have values they will be lost.