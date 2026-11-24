# Program 18.2 Output

```
dataArray:
one
two
three
dataArray:
one
ONE
two
three
dataArray2:
one
two
three
```

You retrieved the first element of dataArray with the following statement:

```
mStr = [dataArray objectAtIndex: 0];
```

Then you appended the string @"ONE" to it with this statement:

```
[mStr appendString: @" ONE"];
```

Notice the value of the first element of both the original array and its copy: Both were modified. Perhaps you can understand why the first element of dataArray was changed but not why its copy was as well. When you get an element from a collection, you get a new reference to that element, but not a new copy. So when the objectAtIndex: method is invoked on dataArray, the returned object points to the same object in memory as the first element in dataArray. Subsequently modifying the string object mStr has the side effect of also changing the first element of dataArray, as you can see from the output.

But what about the copy you made? Why is its first element changed as well? This has to do with the fact that copies, by default, are shallow copies. Thus, when the array was copied with the mutableCopy method, space was allocated for a new array object in memory and the individual elements were copied into the new array. But copying each element in the array from the original to a new location meant just copying the reference from one element of the array to another. The net result was that the elements of both arrays referenced the same strings in memory. This is no different from assigning one object to another, which we covered at the beginning of this chapter.

To make distinct copies of each element of the array, you must perform a deep copy.

This means making copies of the contents of each object in the array, not just copies of the references to the objects (and think about what that implies if an element of an array is itself an array object). But deep copies are not performed by default when you use the copy or mutableCopy methods with the Foundation classes. In Chapter 19, “Archiving,” we show you how to use the Foundation’s archiving capabilities to create a deep copy of an object.