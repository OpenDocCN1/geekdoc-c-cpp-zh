# Outline

+   21.1 Introduction
+   21.2 Collections Overview
+   21.3 Class Array and Enumerators
+   21.3.1 Ch 6 using static Directive
+   21.3.2 Class UsingArray’s static Fields
+   21.3.3 Array Method Sort
+   21.3.4 Array Method Copy
+   21.3.5 Array Method BinarySearch
+   21.3.6 Array Method GetEnumerator and Interface IEnumerable
+   21.3.7 Iterating Over a Collection with foreach
+   21.3.8 LINQ Methods Clear, IndexOf, LastIndexOf and Reverse
+   21.4 Dictionary Collections
+   21.4.1 Dictionary Fundamentals
+   21.4.2 Using the SortedDictionary Collection
+   21.5 Generic LinkedList Collection
+   21.6 Ch 6 Null Conditional Operator ?[]
+   21.7 C# 6 Dictionary Initializers and Collection Initializers
+   21.8 Delegates
+   21.8.1 Declaring a Delegate Type
+   21.8.2 Declaring a Delegate Variable
+   21.8.3 Delegate Parameters
+   21.8.4 Passing a Method Name Directly to a Delegate Parameter
+   21.9 Lambda Expressions
+   21.9.1 Expression Lambdas
+   21.9.2 Assigning Lambdas to Delegate Variables
+   21.9.3 Explicitly Typed Lambda Parameters
+   21.9.4 Statement Lambdas
+   21.10 Introduction to Functional Programming
+   21.11 Functional Programming with LINQ
+   21.11.1 LINQ Extension Methods Min, Max, Sum and Average
+   21.11.2 LINQ Extension Method for Aggregate Extension
+   21.11.3 The Where Extension Method for Filtering Operations
+   21.11.4 Select Extension Method for Mapping Operations
+   21.12 PLINQ: Improving LINQ to Objects Performance with Multicore
+   21.13 (Optional) Covariance and Contravariance for Generic Types
+   21.14 Wrap-Up
+   Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

# 21.1 Introduction

Chapter 19 showed how to create and manipulate custom data structures. The discussion was “low level,” in the sense that we painstakingly created each element of each data structure dynamically with new and modified the data structures by directly manipulating their elements and references to their elements. For the vast majority of apps, there’s no need to build custom data structures. Instead, you can use the prepackaged data-structure classes provided by the .NET Framework. These are known as collection classes—they store collections of data. Each instance of one of these classes is a collection of items. Some examples of collections are the cards you hold in a card game, the songs stored in your computer, the real-estate records in your local registry of deeds (which map book numbers and page numbers to property owners), and the players on your favorite sports team.

# Use the Existing Collection Classes Rather Than Building Your Own

Collection classes enable you to store sets of items by using existing data structures, without concern for how they’re implemented. This is a nice example of code reuse. You can code faster and expect excellent performance, maximizing execution speed and minimizing memory consumption. In this chapter, we discuss