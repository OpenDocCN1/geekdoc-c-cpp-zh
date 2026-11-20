# # Summary

# ## Section 10.1 Introduction

+   - Polymorphism (p. 460) enables us to write programs that process objects that share the same superclass as if they were all objects of the superclass; this can simplify programming.
+   - With polymorphism, we can design and implement systems that are easily extensible. The only parts of a program that must be altered to accommodate new classes are those that require direct knowledge of the new classes that you add to the hierarchy.

# ## Section 10.2 Demonstrating Polymorphic Behavior

+   - When the compiler encounters a method call made through a variable, it determines if the method can be called by checking the variable’s class type. If that class contains the proper method declaration (or inherits one), the call is compiled. At execution time, the type of the object to which the variable refers determines the actual method to use.

# ## Section 10.4 Abstract Classes and Methods

+   - Abstract classes (p. 465) cannot be used to instantiate objects, because they’re incomplete.
+   - The primary purpose of an abstract class is to provide an appropriate superclass from which other classes can inherit and thus share a common design.
+   - Classes that can be used to instantiate objects are called concrete classes (p. 466). They provide implementations of every method they declare (some of the implementations can be inherited).
+   - Programmers often write client code that uses only abstract superclasses (p. 466) to reduce client code’s dependencies on specific subclass types.
+   - Abstract classes sometimes constitute several levels of a hierarchy.
+   - An abstract class normally contains one or more abstract methods (p. 466).
+   - Abstract methods do not provide implementations.
+   - A class that contains any abstract methods must be declared as an abstract class (p. 466). Each concrete subclass must provide implementations of each of the superclass’s abstract methods.
+   - Constructors and static methods cannot be declared abstract.
+   - Abstract superclasses typically can hold references to objects of any concrete class derived from the superclass. Programs typically use such variables to manipulate subclass objects polymorphically.
+   - Polymorphism is particularly effective for implementing layered software systems.

# ## Section 10.5 Case Study: Payroll System Using Polymorphism

+   - A hierarchy designer can demand that each concrete subclass provide an appropriate method implementation by including an abstract method in a superclass.
+   - Most method calls are resolved at execution time, based on the type of the object being manipulated. This process is known as dynamic binding (p. 480) or late binding.
+   - A superclass variable can be used to invoke only methods declared in the superclass.
+   - Operator instanceof (p. 481) determines if an object has the is-a relationship with a specific type.
+   - Every object in Java knows its own class and can access it through Object method getClass (p. 481), which returns an object of type Class (package java.lang).
+   - The is-a relationship applies only between the subclass and its superclasses, not vice versa.

# ## Section 10.6 Allowed Assignments Between Superclass and Subclass Variables

+   - Assigning a superclass reference to a subclass variable is not allowed without an explicit cast.