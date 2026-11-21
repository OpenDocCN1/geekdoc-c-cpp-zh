# # Chapter 9
# Creating Value Types with Enumerations and Structures

After completing this chapter, you will be able to:

+   - Declare an enumeration type.
+   - Create and use an enumeration type.
+   - Declare a structure type.
+   - Create and use a structure type.
+   - Explain the differences in behavior between a structure and a class.

In Chapter 8, “Understanding Values and References,” you learned about the two fundamental types that exist in Microsoft Visual C#: _value types_ and _reference types_. A value type variable holds its value directly on the stack, whereas a reference type variable holds a reference to an object on the heap. In Chapter 7, “Creating and Managing Classes and Objects,” you learned how to create your own reference types by defining classes. In this chapter, you’ll learn how to create your own value types.

C# supports two kinds of value types: _enumerations_ and _structures_. We’ll look at each of them in turn.

# ## Working with Enumerations

Suppose you want to represent the seasons of the year in a program. You could use the integers 0, 1, 2, and 3 to represent spring, summer, fall, and winter, respectively. This system would work, but it’s not very intuitive. If you used the integer value 0 in code, it wouldn’t be obvious that a particular 0 represented spring. It also wouldn’t be a very robust solution. For example, if you declare an _int_ variable named _season_, there is nothing to stop you from assigning it any legal integer value apart from 0, 1, 2, or 3. C# offers a better solution. You can create an enumeration (sometimes called an _enum_ type), whose values are limited to a set of symbolic names.

# ## Declaring an Enumeration

You define an enumeration by using the _enum_ keyword, followed by a set of symbols identifying the legal values that the type can have, enclosed between braces. Here’s how to