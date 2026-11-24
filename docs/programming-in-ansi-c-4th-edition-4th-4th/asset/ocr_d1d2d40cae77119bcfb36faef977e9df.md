# # Arrays

# ## 7.1 INTRODUCTION

So far we have used only the fundamental data types, namely char, int, float, double and variations of int and double. Although these types are very useful, they are constrained by the fact that a variable of these types can store only one value at any given time. Therefore they can be used only to handle limited amounts of data. In many applications, however, we need to handle a large volume of data in terms of reading, processing and printing. To process such large amounts of data, we need a powerful data type that would facilitate efficient storing, accessing and manipulation of data items. C supports a derived data type known as array that can be used for such applications.

An array is a fixed-size collection of elements of the same data type. It is simply a grouping of like-type data. In its simplest form, an array can be used to represent a list of numbers, or a list of names. Some examples where the concept of an array can be used are:

+   - List of temperatures recorded every hour in a day, or a month, or a year.
+   - List of employees in an organization.
+   - List of products and their cost sold by a store.
+   - Test scores of a class of students.
+   - List of customers and their telephone numbers.
+   - Table of daily rainfall data.
+   - and so on.

Since an array provides a convenient structure for representing data, it is classified as one of the data structures in C. Other data structures include structures, lists, queues and trees.

A complete discussion of all other data structures is beyond the scope of this text. However, we shall consider structures in Chapter 10 and lists in Chapter 13.

As we mentioned earlier, an array is a sequence of related data items that share a common name. For instance, we can use an array name salary to represent a set of salaries of a group of employees in an organization. We can refer to the individual salaries by writing a number called index or subscript in brackets after the array name. For example

salary [10] represents the salary of 10th employee. While the complete set of values is referred to as an array, individual values are called elements.

The ability to use a single name to represent a collection of items and to refer to an item by specifying the item number enables us to develop concise and efficient programs. For example, we can use a loop construct, discussed earlier, with the subscript as the control variable to read the entire array, perform calculations, and print out the results.

We can use arrays to represent not only simple lists of values but also tables of data in two, three or more dimensions. In this chapter, we introduce the concept of an array and discuss how to use it and apply the following types of arrays.

+   - One-dimensional arrays
+   - Two-dimensional arrays
+   - Multidimensional arrays

# ## Data Structures

C supports a rich set of derived and user-defined data types in addition to a variety of fundamental types as shown below:

![](bbox=[0.55, 0.38, 0.9, 0.62])

Arrays and structures are referred to as structured data types because they can be used to represent data values that have a structure of some sort. Structured data types provide an organizational scheme that shows the relationships among the individual elements and facilitate efficient data manipulations. In programming parlance, such data types are known as data structures.

In addition to arrays and structures, C supports creation and manipulation of the following data structures:

+   - Linked Lists
+   - Stacks
+   - Queues
+   - Trees