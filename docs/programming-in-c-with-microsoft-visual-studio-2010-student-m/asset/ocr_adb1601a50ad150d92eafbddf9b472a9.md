# Lesson 1
Implementing a Custom Collection Class

+   - What Are Custom Collection Classes?
+   - Generic Collection Interfaces in the .NET Framework
+   - Implementing a Simple Custom Collection Class
+   - Implementing a Dictionary Collection Class

The .NET Framework provides a range of collection classes that enable you to store and retrieve data by using a variety of semantics. For example, the Queue class enables you to store and retrieve data in a first-in, first-out (FIFO) manner, and the Stack class implements a last-in, first-out (LIFO) mechanism. Other collection classes, such as the Hashtable class, enable you to store data and access it by using a key in the form of a dictionary. If none of the collection classes that the .NET Framework class library provides meet the specific requirements of an application, you can implement your own custom collection class.

The C# language provides several features that are intended to be used with collections. When you develop a custom collection class, you must ensure that you implement the necessary functionality to support these features. For example, you may need to ensure that collection initializers can be used with your collection and you can iterate over the items in a collection. This lesson introduces you to custom collection classes. It also introduces you to the interfaces that the .NET Framework includes, which you can implement to provide this support.