13, and assigns the array's reference to parameter array in an attempt to overwrite reference firstArray in the caller—this, of course, does not happen, because the reference was passed by value. After method FirstDouble executes, the foreach statement at lines 33–36 displays firstArray's contents, demonstrating that the values of the elements have been changed by the method. The if...else statement at lines 39–47 uses the == operator to compare references firstArray (which we just attempted to overwrite) and firstArrayCopy. The expression in line 39 evaluates to true if the operands of operator == refer to the same object. In this case, the object represented by firstArray is the array created in line 11—not the array created in method FirstDouble (line 100)—so the original reference stored in firstArray was not modified.

# *Method SecondDouble*

Lines 50-87 perform similar tests, using array variables secondArray and secondArrayCopy, and method SecondDouble (lines 105–115). Method SecondDouble performs the same operations as FirstDouble, but receives its array argument using keyword ref. In this case, the reference stored in secondArray after the method call is a reference to the array created in line 114 of SecondDouble, demonstrating that a variable passed with keyword ref can be modified by the called method so that the variable in the caller actually points to a different object—in this case, an array created in SecondDouble. The if...else statement in lines 79–87 confirms that secondArray and secondArrayCopy no longer refer to the same array.

**Software Engineering Observation 8.3**
When a method receives a reference-type parameter by value, a copy of the object's reference is passed. This prevents a method from overwriting references passed to that method. In the vast majority of cases, protecting the caller's reference from modification is the desired behavior. If you encounter a situation where you truly want the called procedure to modify the caller's reference, pass the reference-type parameter using keyword ref—but, again, such situations are rare.

**Software Engineering Observation 8.4**
In C#, references to objects (including arrays) are passed to called methods. A called method—receiving a reference to an object in a caller—can interact with, and possibly change, the caller's object.

# 8.14 Wrap-Up

This chapter began our introduction to data structures, using arrays to store data in and retrieve data from lists and tables of values. You saw how arrays are declared, created and initialized. We presented examples demonstrating common array manipulations. We introduced C#'s last control statement—the foreach iteration statement—which provides a concise and less error-prone notation for accessing data in arrays and other data structures.

We demonstrated implicitly typed local variables (with keyword var) for which the compiler determines variable types, based on their initializer values. We introduced the exception-handling mechanism and used it to allow a program to continue executing when it attempted to access an array element outside the array's bounds.