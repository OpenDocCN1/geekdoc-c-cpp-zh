We used arrays to simulate shuffling and dealing playing cards. In that example, we introduced C# 6’s getter-only auto-implemented properties, which define properties that can be used to get, but not set, a value. We also discussed auto-property initialization for auto-implemented properties.

We presented two versions of an instructor GradeBook case study that used arrays to maintain sets of student grades in memory and analyze student grades. Finally, we demonstrate how to define methods that receive variable-length argument lists and how to process command-line arguments passed to Main as a string array.

We continue our coverage of data structures in Chapter 9, where we discuss List, which is a dynamically resizable array-based collection. Chapter 18 discusses searching and sorting algorithms. Chapter 19 introduces dynamic data structures, such as lists, queues, stacks and trees, that can grow and shrink as apps execute. Chapter 20 presents generics, which provide the means to create general models of methods and classes that can be declared once, but used with many different data types. Chapter 21 introduces the data-structure classes provided by the .NET Framework, some of which use generics to allow you to specify the exact types of objects that a particular data structure will store. You should almost always use these predefined data structures instead of building your own. Chapter 21 discusses many data-structures classes that can grow and shrink in response to an app’s changing storage requirements. The .NET Framework also provides class Array, which contains utility methods for array manipulation, such as the Resize method introduced in this chapter. Chapter 21 uses several static methods of class Array to perform such manipulations as sorting and searching the data in an array.

We’ve now introduced the basic concepts of classes, objects, control statements, methods and arrays. In Chapter 9, we introduce Language Integrated Query (LINQ), which enables you to write expressions that can retrieve information from a wide variety of data sources, such as arrays. You’ll see how to search, sort and filter data using LINQ.

# ## Summary

# ### Section 8.1 Introduction

+   - Arrays are data structures consisting of related data items of the same type. Arrays are fixed-length entities—they remain the same length once they’re created.

# ### Section 8.2 Arrays

+   - Arrays are reference types.

+   - The elements of an array can be either value or reference types (including other arrays).

+   - An app refers to an array element with an array-access expression that includes the name of the array, followed by the index of the particular element in square brackets ([]).

+   - The first element in every array has index zero and is sometimes called the zeroth element.

+   - An array’s Length property returns the number of elements in the array.

# ### Section 8.3 Declaring and Creating Arrays

+   - To create an array instance, you specify the type and the number of array elements as part of an array-creation expression that uses keyword new, such as

```
int[] a = new int[12];
```