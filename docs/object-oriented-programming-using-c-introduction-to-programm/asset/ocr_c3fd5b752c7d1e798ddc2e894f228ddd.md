Don't confuse a child class with an object; an object is a very specific instance of a class. For example, Animal, Horse, and Stallion are all classes, listed in descending order of inheritance. An object (with an exaggeratedly long name) might be theBlackStallionInStallSixteen.

Generally, inheritance terms for base and derived classes are used in pairs. That is, if one programmer calls the base class a 'parent' class, then he probably uses the term 'child class' for the descendant. Similarly, 'superclass' and 'subclass' go together, as do 'ancestor' and 'descendant'.

In many real-life cases, a derived class might not possess all of its parents' traits. For example, you may be the only redhead in your family, and some fruits should not be eaten. Similarly, child class members might not possess all the traits of their parents' class. For example, members of the FirstYearStudent class might require a different display format than members of the Student class. Thus, a useful feature of C++ inheritance is that the descendant class can override inappropriate attributes from the parent. When you override a function, you substitute one version of the function for another.

Object-oriented programmers say that inheritance supports generalization and specialization. That is, base classes are more general, and derived classes are more specialized cases of their base classes.

# T T F
TWO TRUTHS AND A LIE: UNDERSTANDING INHERITANCE

+   1. A base class is the same thing as a derived class.
+   2. A superclass is an ancestor to a subclass.
+   3. A child class function can override the parent's version.

# UNDERSTANDING THE ADVANTAGES PROVIDED BY INHERITANCE

Inheritance is considered a basic building block of object-oriented programming. To be truly 'object-oriented,' a programming language must allow inheritance. One major feature of object-oriented programming is its ability to create classes from ones that already exist. Programs in which you derive new classes from existing classes offer several advantages:

+   » You save time because much of the code needed for your class is already written.
+   » You save additional time because the existing code has already been tested—that is, you know it works correctly; it is reliable.