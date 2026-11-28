# Program 16-19 (continued)

```
62      {
63      // Save the swap index
64      transpositions.push_back(k);
65      swap(str[k], str[k+1]);
66      }
67      }
68      upperBound--;
69      }
70  }
```

# Program Output

The first word is spot
The second word is stop
The transformation steps are:
spot pspot post opst ospt sopt sopt stop

# Review Questions and Exercises

# Fill-in-the-Blank

+   1. The line containing a throw statement is known as the ______.
+   2. The ______ block should enclose code that directly or indirectly might cause an exception to be thrown.
+   3. The ______ block handles an exception.
+   4. When writing function or class templates, you use a(n) ______ to specify a generic data type.
+   5. The beginning of a template is marked by a(n) ______.
+   6. When declaring objects of class templates, the ______ you wish to pass into the type parameter must be specified.
+   7. A(n) ______ container organizes data in a sequential fashion similar to an array.
+   8. A(n) ______ container uses keys to rapidly access elements.
+   9. ______ are pointer-like objects used to access information stored in a container.

# C++ Language Elements

+   10. Modify the SimpleVector template presented in this chapter to include an overloaded assignment operator.

# Algorithm Workbench

+   11. Write a function template that takes a generic array of a given size as a parameter and reverses the order of the elements in the array. The first parameter of the function should be the array, and the second parameter should be the size of the array.
+   12. Write a function template that is capable of adding any two numeric values and returning the result.