# Section 9.3 protected Members

+   • A superclass's public members are accessible wherever the program has a reference to an object of that superclass or one of its subclasses.
+   • A superclass's private members can be accessed directly only within the superclass's declaration.
+   • A superclass's protected members (p. 429) have an intermediate level of protection between public and private access. They can be accessed by members of the superclass, by members of its subclasses and by members of other classes in the same package.
+   • A superclass's private members are hidden in its subclasses and can be accessed only through the public or protected methods inherited from the superclass.
+   • An overridden superclass method can be accessed from a subclass if the superclass method name is preceded by super (p. 429) and a dot (.) separator.

# Section 9.4 Relationship Between Superclasses and Subclasses

+   • A subclass cannot access the private members of its superclass, but it can access the non-private members.
+   • A subclass can invoke a constructor of its superclass by using the keyword super, followed by a set of parentheses containing the superclass constructor arguments. This must appear as the first statement in the subclass constructor's body.
+   • A superclass method can be overridden in a subclass to declare an appropriate implementation for the subclass.
+   • The @Override annotation (p. 433) indicates that a method should override a superclass method. When the compiler encounters a method declared with @Override, it compares the method's signature with the superclass's method signatures. If there isn't an exact match, the compiler issues an error message, such as "method does not override or implement a method from a supertype."
+   • Method toString takes no arguments and returns a String. The Object class's toString method is normally overridden by a subclass.
+   • When an object is output using the %s format specifier, the object's toString method is called implicitly to obtain its String representation.

# Section 9.5 Constructors in Subclasses

+   • The first task of a subclass constructor is to call its direct superclass's constructor to ensure that the instance variables inherited from the superclass are initialized.

# Section 9.6 Class Object

+   • See the table of class Object's methods in Fig. 9.12.

# Self-Review Exercises

# 9.1

Fill in the blanks in each of the following statements:

+   a) ______ is a form of software reusability in which new classes acquire the members of existing classes and embellish those classes with new capabilities.
+   b) A superclass's ______ members can be accessed in the superclass declaration _and_ in subclass declarations.
+   c) In a(n) ______ relationship, an object of a subclass can also be treated as an object of its superclass.
+   d) In a(n) ______ relationship, a class object has references to objects of other classes as members.
+   e) In single inheritance, a class exists in a(n) ______ relationship with its subclasses.