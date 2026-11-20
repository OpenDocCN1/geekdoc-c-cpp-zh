![](bbox=[0.12, 0.08, 0.75, 0.33])

You evaluate each node in one of two ways:

+   1) If it's a number, return its value
+   2) If it's an operator, compute the values of the two sub-trees and perform the operation

Building such a tree requires that you work with the raw data structure—you're not going to be able to do it with just a map. If your only tool is the STL, it will be hard to solve this problem; if you understand binary trees and recursion, it becomes much simpler.

# Learning more about the STL

If you want to learn more about what is available in the STL, there are a few good resources:

The SGI has a website with a great deal of STL documentation: http://www.sgi.com/tech/stl/. Another good resource is Scott Meyers's book Effective STL, which will introduce you to many STL concepts and idioms. The site http://en.cppreference.com/w/cpp also has excellent documentation for many STL elements and while not meant as an introduction to the STL, it provides good reference material for the C++ standard library.

# Quiz yourself

+   1. When is using a vector appropriate?
+   A. You need to store an association between key and value
+   B. You need to be able to maximize performance when changing the collection of items
+   C. You don't want to worry about the details of updating your data structure
+   D. Like a suit at a job interview, a vector is always appropriate

+   2. How do you remove all items at once from a map?
+   A. Set the item to an empty string
+   B. Call `erase`
+   C. Call `empty`
+   D. Call `clear`