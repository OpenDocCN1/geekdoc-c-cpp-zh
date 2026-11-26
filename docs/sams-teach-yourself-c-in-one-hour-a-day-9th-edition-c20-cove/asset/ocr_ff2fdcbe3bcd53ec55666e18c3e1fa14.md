# Lesson 21. Understanding Function Objects

Function objects, or functors, might sound exotic or intimidating, but they are entities of C++ that you have probably seen, if not also used, without even realizing it.

In this lesson, you learn

+   - What function objects are
+   - How to use function objects as predicates
+   - How unary and binary predicates are implemented using function objects

# Function Objects and Predicates

On a conceptual level, function objects are objects that work as functions. On an implementation level, however, function objects are objects of a class that implement operator(). Although functions and function pointers can also be classified as function objects, it is the capability of an object of a class that implements operator() to carry state (that is, values in member attributes of the class) that makes it useful with Standard Template Library (STL) algorithms.

Function objects can be classified into the following types:

+   - Unary function: A function called with one argument; for example, f(x). When a unary function returns a bool, it is called a predicate.
+   - Binary function: A function called with two arguments; for example, f(x, y). A binary function that returns a bool is called a binary predicate.

Function objects that return a Boolean type are naturally suited for use in algorithms that help in decision making. find() and sort() are two such algorithms that you learned about in previous lessons. A function object that combines two function objects is called an adaptive function object.

> > Tip
> 
> A function object is also called a functor.

# Typical Applications of Function Objects

It is possible to explain function objects in pages and pages of theoretical explanations. It is also possible to understand how they look and work by examining tiny sample applications. Let’s take the practical approach and dive straight into the world of C++ programming with function objects!