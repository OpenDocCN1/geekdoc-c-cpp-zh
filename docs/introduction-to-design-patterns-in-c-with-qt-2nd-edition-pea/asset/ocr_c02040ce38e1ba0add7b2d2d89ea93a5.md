+   2. Write a template version of `swap()`, based on Example 5.13. Write client code to test it thoroughly.
+   
+   3. Are there any types for which `swap()` does not work?
+   
+   4. Specify the restrictions on the class parameter in your template swap function.

# 11.1.2 Class Templates

Like functions, classes can use parameterized types. A class template specifies how to produce generic data structures of a particular type. All Qt container classes and, of course, all containers in the Standard Template Library (STL), are parameterized. The parameter is the answer to the question, “Container of what?” Figure 11.1 shows a UML diagram of two template classes.

![](bbox=[0.38, 0.41, 0.62, 0.7])

FIGURE 11.1 Template-Based Stack

UML locates the template parameter in a small offset box in the upper-right corner of the class box. Example 11.3 contains definitions for these classes.