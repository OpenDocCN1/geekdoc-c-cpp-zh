convert constructors can be found in the C++ string class. That class provides a convert constructor from C-strings:

```
```cpp
class string
{
    // Only the convert constructor is shown
public:
    string(char *);
};
```
```

The presence of this convert constructor allows programmers to pass C-strings to functions that expect string object parameters, assign C-strings to string objects, and use C-strings as initial values of string objects:

```
```cpp
string str = "Hello";
str = "Hello There!";
```
```

In a way, convert constructors work in a way that is the opposite of the type conversion operators covered in a previous section: whereas type conversion operators convert an object to a value of another type, convert constructors convert a value of a given type to an object of the class.

+   **Checkpoint**
+   11.31 What are the benefits of having operator functions that perform object conversion?
+   11.32 Why is it not necessary to specify a return type for an operator function that performs data type conversion?
+   11.33 Assume that there is a class named BlackBox. Write a prototype for a member function that converts BlackBox to int.
+   11.34 Assume there are two classes, Big and Small. Write a prototype for the convert constructor that converts objects of type Small to objects of type Big.

# 11.9 Aggregation and Composition

**CONCEPT:** Class aggregation occurs when an object of one class owns an object of another class. Class composition is a form of aggregation where the owner class controls the lifetime of the owned class.

In Chapter 7, you learned that a class can contain members that are themselves objects of other classes. When a class C contains a member that is an object of another class D, every object of C will have inside it an object of the class D. This creates a has-a relationship between C and D. In this type of relationship, every instance of C has, or owns, an instance of the class D. In C++, such ownership usually occurs as result of C having a member of type D, but it can also occur as result of C having a pointer to an object of D. The term aggregation is often broadly used to describe situations in which objects of one class own objects of other classes.

# Member Initialization Lists

Consider the following Person and Date classes.