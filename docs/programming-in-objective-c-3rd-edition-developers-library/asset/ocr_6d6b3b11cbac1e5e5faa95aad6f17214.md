```
[myInt release];
NSLog (@"After release = %lx",
       (unsigned long) [myInt retainCount]);

[myArr removeObjectAtIndex: 0];
NSLog (@"After removal from array = %lx",
       (unsigned long) [myInt retainCount]);

[myInt2 release];
[pool drain];

return 0;
}
```

# Program 17.1 Output

```
myInt retain count = 1
after adding to array = 2
after assignment to myInt2 = 2
myInt after retain = 3
myInt2 after retain = 3
after release = 2
after removal from array = 1
```

The NSNumber object myInt is set to the integer value 100, and the output shows that it has an initial retain count of 1. Next, the object is added to the array myArr using the addObject: method. Note that its reference count then goes to 2. The addObject: method does this automatically; if you check your documentation for the addObject: method, you will see this fact described there. Adding (or inserting) an object into any type of collection increments its reference count. That means if you subsequently release the object you’ve added, it will still have a valid reference from within the array and won’t be deallocated.

Next, you assign myInt to myInt2. Note that this doesn’t increment the reference count—this could mean potential trouble later. For example, if the reference count for myInt were decremented to 0 and its space were released, myInt2 would have an invalid object reference (remember that the assignment of myInt to myInt2 doesn’t copy the actual object—only the pointer in memory to where the object is located).

Because myInt now has another reference (through myInt2), you increment its reference count by sending it a retain message. This is done in the next line of Program 17.1. As you can see, after sending it the retain message, its reference count becomes 3. The first reference is the actual object itself, the second is from the array, and the third is from the assignment. Although storing the element in the array creates an automatic increase in the reference count, assigning it to another variable does not, so you must do that yourself. Notice from the output that both myInt and myInt2 have a reference count of 3; that’s because they both reference the same object in memory.

Let’s assume that you’ve finished using the myInt object in your program. You can tell the system that by sending a release message to the object. As you can see, its reference count then goes from 3 back down to 2. Because it’s not 0, the other references to the