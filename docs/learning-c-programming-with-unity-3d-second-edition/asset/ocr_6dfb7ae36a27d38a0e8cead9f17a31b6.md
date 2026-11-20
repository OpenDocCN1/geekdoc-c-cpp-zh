```
sorted.Reverse();
sorted.CopyTo(messyInts);
```

Having some numbers rearranged is great, but there’s little inherent value to the numbers if there are no associated objects in the scene that relate to the numeric values. The `Sort()` function is good for simple matters where the data that’s sorted has no association with anything in particular outside of the array. However, should we want to compare GameObjects in the scene, we might need to do something more useful.

# 5.11.5 What We’ve Learned

Making a custom sorting system requires some new concepts, which we have yet to get to. A specific type of class called an interface is required to create our own system of sorting. We could use this class in many different ways and take advantage of the power behind C#’s library.

A performance issue comes up with array lists. We may add objects to an ArrayList by simply using `MyArrayList.Add(someObject);`, which is easy. When we need to see what’s in that array list, we begin to have a few problems.

As this was mentioned at the beginning of this chapter we didn’t find out what happens if we use the following.

```
ArrayList arraylist = new ArrayList();
...
arraylist.Add(123);
arraylist.Add("strings");
```

We have an issue with the above code fragment. If we assumed the ArrayList would only contain numbers, multiplying 123 by “strings” would result in an error. Of course we can’t multiply these two very different types. We’d need to do a few tricks to check if we’re allowed to multiply two objects from the ArrayList. First, we’d check if both are indeed numbers, if they are then we can proceed with a multiplication statement. If not, then we’d have to find another two objects which are numbers or we’d get an error.

This process takes time, and if the array list is big, then we’ll be spending a great deal of time on checking object types. If we use a regular array, we can be sure that each object in the array is the same type, or possibly null. Checking against null for each object in the list is an extra step in the process. Reducing the number of steps your function need to work will speed up your functions and code will run faster.

When dealing with arrays, we might need to stuff an array into an array. Each array inside of an array can be of a different size. Imagine array A to be 10 items long. At A[0], you can create another array B that is, for example, 3 items long. If each index of A is of a different size, you’ve created what is called a jagged array.

# 5.12 Strings

Strings are collections of letters. C# has no concept of what words are, so a string is nothing more than a collection of meaningless letters. When you use a string, it’s important to remember that the data stored in it is not like words.

# 5.12.1 Declaring a String

Basically, strings are presented to the computer by using the " or ' operator. Strings act somewhat like an array, so we’ve held off until after we looked at arrays before getting to strings. Later on, strings will become a bit more useful, once we start naming GameObjects.