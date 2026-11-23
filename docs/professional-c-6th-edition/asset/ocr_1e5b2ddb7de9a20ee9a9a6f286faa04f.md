```
s = createObject();
println("");
Spreadsheet s2 { 5, 6 };
s2 = s;
}
```

Chapter 1 introduces the vector. A vector grows dynamically in size to accommodate new objects. This is done by allocating a bigger chunk of memory and then copying or moving the objects from the old vector to the new and bigger vector. If the compiler finds a noexcept move constructor, the objects are moved instead of copied. Because they are moved, there is no need for any deep copying, making it much more efficient.

After adding print statements to all constructors and assignment operators of the Spreadsheet class, the output of the preceding test program can be as follows. The numbers to the right of each line are not part of the actual output but added in this text to make it easier to refer to specific lines in the discussion that follows. This output and the following discussion are based on the version of the Spreadsheet class using the move-and-swap idiom to implement its move operations, and on the Microsoft Visual C++ 2022 compiler for a release build of the code. The C++ standard does not specify the initial capacity of a vector nor its growth strategy, so the output can be different on different compilers.

+   Iteration 0
+   Normal constructor (1)
+   Move constructor (2)
+   
+   Iteration 1
+   Normal constructor (3)
+   Move constructor (4)
+   Move constructor (5)
+   
+   Normal constructor (6)
+   Normal constructor (7)
+   Move assignment operator (8)
+   Move constructor (9)
+   
+   Normal constructor (10)
+   Copy assignment operator (11)
+   Normal constructor (12)
+   Copy constructor (13)

On the first iteration of the loop, the vector is still empty. Take the following line of code from the loop:

```
vec.push_back(Spreadsheet { 100, 100 });
```

With this line, a new Spreadsheet object is created, invoking the normal constructor (1). The vector resizes itself to make space for the new object being pushed in. The created Spreadsheet object is then moved into the vector, invoking the move constructor (2).

On the second iteration of the loop, a second Spreadsheet object is created with the normal constructor (3). At this point, the vector can hold one element, so it's again resized to make space for