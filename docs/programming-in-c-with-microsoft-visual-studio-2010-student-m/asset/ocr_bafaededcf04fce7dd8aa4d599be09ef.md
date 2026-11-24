# # Module Overview

+   - Using Collections
+   - Creating and Using Generic Types
+   - Defining Generic Interfaces and Understanding Variance
+   - Using Generic Methods and Delegates

In this course, you have seen how to develop types for use in your application, and created instances of types by using a named instance, or by storing several instances in an array. When you develop an application, you will often want to create multiple instances of a type. However, you may not want to specifically name each instance and you may need more flexibility than you can achieve by using arrays. In this module, you will learn about collection classes and how you can use them with greater flexibility than a simple array.

The basic collection classes introduce a new problem. Classes that act on other types are often not type-safe. For example, many collection classes frequently use the Object type to store items, and must then be cast back to their original type before they can be used. It is the programmer's responsibility to ensure that the correct casts are performed, and it is easy to introduce errors by casting an item to the wrong type. This module introduces generics and how you can use generic classes to maintain type integrity and avoid issues that are associated with a lack of type safety.