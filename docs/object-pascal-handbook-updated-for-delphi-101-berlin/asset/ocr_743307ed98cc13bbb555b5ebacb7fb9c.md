not copied). Of course, you can use var or const record parameters to modify the default behavior for passing record type parameters.

# Private, Protected, and Public

A class can have any amount of data fields and any number of methods. However, for a good object-oriented approach, data should be hidden, or encapsulated, inside the class using it. When you access a date, for example, it makes no sense to change the value of the day by itself. In fact, changing the value of the day might result in an invalid date, such as February 30th. Using methods to access the internal representation of an object limits the risk of generating erroneous situations, as the methods can check whether the date is valid and refuse to modify the new value if it is not. Proper encapsulation is particularly important because it gives the class writer the freedom to modify the internal representation in a future version.

The concept of encapsulation is quite simple: just think of a class as a “black box” with a small, visible portion. The visible portion, called the class interface, allows other parts of a program to access and use the objects of that class. However, when you use the objects, most of their code is hidden. You seldom know what internal data the object has, and you usually have no way to access the data directly. Rather you use the methods to access the data of an object or act on it.

Encapsulation using private and protected members is the object-oriented solution to a classic programming goal known as information hiding.

Object Pascal has three basic access (or visibility) specifiers: private, protected, and public. A fourth one, published, will be discussed in the Chapter 10. Here are the three basic ones:

+   - The private access specifier denotes fields and methods of a class that are not accessible outside the unit (the source code file) that declares the class.
+   - The public access specifier denotes fields and methods that are freely accessible from any other portion of a program as well as in the unit in which they are defined.
+   - The protected access specifier is used to indicate methods and fields with limited visibility. Only the current class and its derived classes (or subclasses) can access protected elements. We’ll discuss this keyword again in the “Protected Fields and Encapsulation” section of the next chapter.