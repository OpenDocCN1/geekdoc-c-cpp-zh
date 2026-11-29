On the other hand, by letting execution continue, and allowing v1 to be assigned to v2, the execution at Line 6 in Listing 1.4 would show a very different heap.

![](bbox=[0.08, 0.2, 0.75, 0.55])

Notice how, in Figure 1.5, both object pointers are referencing only the one class instance after the assignment. Variable assignment with reference types makes the object pointers on the stack the same, and so they both point to the same object on the heap.

# Passing parameters

When you pass a value type as a parameter, all you actually pass to the calling method is a copy of the variable. Any changes that are made to the passed variable within the method call are isolated to the method.

Having copies of value types on the stack isn't usually a problem, unless the value type is large, as can be the case with structs. While structs are value types and, as such, are also