
## Task 3: Modify the test harness to use the BuildTree method

- 1. In the task list, locate the TODO - Modify the test harness to use the BuildTree method task, and then double-click this task.

This task is located in the Main method of the Program.cs class file in the TestHarness project.

- 2. In the Main method, remove the existing code that instantiates the tree object and adds the first five values to the tree. Replace this code with a statement that calls the BuildTree method to create a new Tree object named tree, based on the integer type, with the following integer values:

- a. 1
- b. 4
- c. 7
- d. 3
- e. 4
- f. 5

- 3. Build the solution and correct any errors.
- 4. Run the application.
- 5. Verify that the output in the console window resembles the following code example.

```
Current Tree:
1
3
4
4
5
7
Add 15
Current Tree:
1
3
4
4
5
7
15
Remove 5
Current Tree:
1
3
4
4
7
15
```

- 6. Press ENTER to close the console window.
- 7. Close Visual Studio.

## Lab Review

### Review Questions

- In the lab, you defined a generic interface with a type parameter. How did you constrain the types that can be used with a class that implements this interface?
- In the lab, you used the name **TItem** for the type parameter of the **Tree** class, and the name **TreeItem** for the static generic method in the class. Why did you not use the same name in both instances?

### Review Questions

- 1. In the lab, you defined a generic interface with a type parameter. How did you constrain the types that can be used with a class that implements this interface?

- 2. In the lab, you used the name **TItem** for the type parameter of the **Tree** class, and the name **TreeItem** for the static generic method in the class. Why did you not use the same name in both instances?

## Module Review and Takeaways

- Review Questions
- Best Practices

### Review Questions

- 1. What are the main advantages of using a collection class instead of an array?
- 2. How do generic collection classes differ from nongeneric collection classes?
- 3. When would you use a generic type instead of a nongeneric type?

### Best Practices Related to Collections

Supplement or modify the following best practices for your own work situations:

- Use collections instead of arrays where you do not know the size of the collection in advance.
- Use Hashtable objects for large key-value pair collections, but avoid them for smaller collections.

### Best Practices Related to Generic Types

Supplement or modify the following best practices for your own work situations:

- Use generic types wherever possible to improve type safety.
- Use constraints on generic types to provide control over types that are used with your generic classes.

### Best Practices Related to Generic Methods and Delegates

Supplement or modify the following best practices for your own work situations:

- Use the **Action** and **Func** generic delegates instead of custom delegates wherever possible.

### Best Practices Related to Variant Interfaces

Supplement or modify the following best practices for your own work situations:

- Use the *in* and *out* keywords to specify covariant and contravariant type parameters wherever possible. In this way, you can make your generic interfaces as flexible as possible.

## Module 13

## Building and Enumerating Custom Collection Classes

- Contents:
- Lesson 1: Implementing a Custom Collection Class 13-3
- Lesson 2: Adding an Enumerator to a Custom Collection Class 13-21
- Lab: Building and Enumerating Custom Collection Classes 13-37

### Module Overview

- Implementing a Custom Collection Class
- Adding an Enumerator to a Custom Collection Class

When you develop applications, you often need to store collections of objects. In many circumstances, you can use the collection classes that the Microsoft® .NET Framework includes; however, sometimes these collection classes do not provide the functionality that you require. For example, you may need to store objects in a sorted order that is based on a custom sorting algorithm.

This module introduces you to custom collection classes. It also explains how you can develop collection classes that support the language constructs that C# provides, such as enumeration and collection initialization.

### Objectives

After completing this module, you will be able to:

- Implement a custom collection class.
- Define an enumerator in a custom collection class.

### Lesson 1
Implementing a Custom Collection Class

- What Are Custom Collection Classes?
- Generic Collection Interfaces in the .NET Framework
- Implementing a Simple Custom Collection Class
- Implementing a Dictionary Collection Class

The .NET Framework provides a range of collection classes that enable you to store and retrieve data by using a variety of semantics. For example, the Queue class enables you to store and retrieve data in a first-in, first-out (FIFO) manner, and the Stack class implements a last-in, first-out (LIFO) mechanism. Other collection classes, such as the Hashtable class, enable you to store data and access it by using a key in the form of a dictionary. If none of the collection classes that the .NET Framework class library provides meet the specific requirements of an application, you can implement your own custom collection class.

The C# language provides several features that are intended to be used with collections. When you develop a custom collection class, you must ensure that you implement the necessary functionality to support these features. For example, you may need to ensure that collection initializers can be used with your collection and you can iterate over the items in a collection. This lesson introduces you to custom collection classes. It also introduces you to the interfaces that the .NET Framework includes, which you can implement to provide this support.

### Objectives

After completing this lesson, you will be able to:

- Describe the purpose of a custom collection class.
- Describe the generic interfaces that the .NET Framework provides, which custom collection classes should implement.
- Implement a simple collection class.
- Implement a dictionary collection class.

### What Are Custom Collection Classes?

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_256_0.png)

### Key Points

A custom collection class is a class that enables you to store and retrieve a collection of objects and that implement the various interfaces that the .NET Framework defines. By implementing the interfaces that the .NET Framework defines, custom collection classes can provide support for language constructs. For example, to use a collection class with the foreach construct, the collection class must provide an enumerator. The IEnumerable interface defines the GetEnumerator method, and you should implement this interface. In addition, an enumerator must provide methods that the IEnumerator interface defines, which an application can use to move through the items in a collection in an orderly manner.

If you must support Language-Integrated Query (LINQ) queries, you should implement the ICollection interface. This interface extends the IEnumerable interface with methods to convert the collection into a queryable object.

Note: LINQ is described in more detail in a later module.

Depending on the features that you want to provide in a custom collection class, you can also implement other interfaces. For example, if you must provide access to elements in a collection by using an index, you should implement the IList interface.

The .NET Framework includes both generic and nongeneric versions of the collection's interfaces. Depending on your requirements, you can choose to develop either a generic or a nongeneric custom collection class. Nongeneric custom collection classes are typically designed to work with a specific type, which may limit their use in other applications, or you can design them to store and retrieve System.Object items, which may have an impact on performance and type safety. Unless you have a specific reason to implement a nongeneric collection class, you should normally use a generic collection class.

Question: When might you develop a custom collection class?
