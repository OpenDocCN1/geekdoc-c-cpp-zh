**Note**
Note that Xcode inserts a space after the * when it generates the first line in main that creates an NSAutoreleasepool object. It's not needed, so we won't do that for our objects, as most programmers don't either.

The asterisk (*) in front of myFraction in its declaration says that myFraction is actually a reference (or pointer) to a Fraction object. The variable myFraction doesn't actually store the fraction data (that is, its numerator and denominator values). Instead, it stores a reference—which is actually a memory address—indicating where the object's data is located in memory. When you first declare myFraction as shown, its value is undefined as it has not been set to any value and does not have a default value. We can conceptualize myFraction as a box that holds a value. Initially the box contains some undefined value, as it hasn't been assigned any value. This is depicted in Figure 3.2.

![](bbox=[0.39, 0.35, 0.6, 0.39])

Figure 3.2 Declaring Fraction *myFraction;

When you allocate a new object (using alloc, for example) enough space is reserved in memory to store the object's data, which includes space for its instance variables, plus a little more. The location of where that data is stored (the reference to the data) is returned by the alloc routine, and assigned to the variable myFraction. This all takes place when this statement in executed in Program 3.2. myFraction = [Fraction alloc];

The allocation of the object and the storage of the reference to that object in myFraction is depicted in Figure 3.3:

![](bbox=[0.2, 0.6, 0.78, 0.68])

Figure 3.3 Relationship between myFraction and its data

**Note**
There's some more data stored with the object than that indicated, but you don't need to worry about that here. You'll note that the instance variables are shown as being set to 0. That's currently being handled by the alloc method. However, the object still has not been properly initialized. You still need to use the init method on the newly allocated object.

Notice the directed line in Figure 3.3. This indicates the connection that has been made between the variable myFraction and the allocated object. (The value stored inside myFraction is actually a memory address. It's at that memory address that the object's data is stored.)