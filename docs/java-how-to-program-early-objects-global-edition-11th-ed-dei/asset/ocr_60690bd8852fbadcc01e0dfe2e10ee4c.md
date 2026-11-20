+   f) A superclass’s _____ members are accessible anywhere that the program has a reference to an object of that superclass or to an object of one of its subclasses.
+   g) When an object of a subclass is instantiated, a superclass _____ is called implicitly or explicitly.
+   h) Subclass constructors can call superclass constructors via the _____ keyword.

# 9.2

State whether each of the following is true or false. If a statement is false, explain why.

+   a) Superclass constructors are not inherited by subclasses.
+   b) A has-a relationship is implemented via inheritance.
+   c) A Car class has an is-a relationship with the SteeringWheel and Brakes classes.
+   d) When a subclass redefines a superclass method by using the same signature, the subclass is said to overload that superclass method.

# Answers to Self-Review Exercises

# 9.1

a) Inheritance. b) public and protected. c) is-a or inheritance. d) has-a or composition. e) hierarchical. f) public. g) constructor. h) super.

# 9.2

a) True: b) False. A has-a relationship is implemented via composition. An is-a relationship is implemented via inheritance. c) False. This is an example of a has-a relationship. Class Car has an is-a relationship with class Vehicle. d) False. This is known as overriding, not overloading—an overloaded method has the same name, but a different signature.

# Exercises

# 9.3

(Recommended: Using Composition Rather Than Inheritance) Many programs written with inheritance could be written with composition instead, and vice versa. Rewrite class BasePlusCommissionEmployee (Fig. 9.11) of the CommissionEmployee–BasePlusCommissionEmployee hierarchy so that it contains a reference to a CommissionEmployee object, rather than inheriting from class CommissionEmployee. Reset BasePlusCommissionEmployee to demonstrate that it still provides the same functionality.

# 9.4

(Opportunities for Defects) Every additional line of code is an opportunity for a defect. Discuss the ways in which inheritance promotes defect reduction.

# 9.5

(Sports Inheritance Hierarchy) Draw an inheritance hierarchy for types of sports similar to the hierarchy shown in Fig. 9.2. Use Sports as the superclass of the hierarchy, then extend Sports with classes IndoorSports and OutdoorSports. Continue to extend the hierarchy as deep (i.e., as many levels) as possible. For example, Badminton, TableTennis, and Chess might extend IndoorSports, and Football, Baseball, and Rugby might be subclasses of OutdoorSports. After drawing the hierarchy, discuss the relationships that exist between the classes. (Note: You do not need to write any code for this exercise.)

# 9.6

(Book Hierarchy) Books can come in various formats, like paper books, audio books, ebooks, etc. Create a generic class Book that has as common attributes the title, the year of publication, and the author. The constructor of this class should instantiate all three attributes. Override the toString method of class Book that returns a string that contains the value of its attributes. Create a subclass PrintBook that extends Book with attributes numPages and ISBN. Create another subclass AudioBook which has the book’s size (in MB), its play length and the playback artist’s name as attributes. Both PrintBook and AudioBook classes override the toString method inherited from Book. Write a Java application to demonstrate the usage of this hierarchy.

# 9.7

(protected is private) Some programmers prefer not to use protected access, because they believe it breaks the encapsulation of the superclass. Discuss the relative merits of using protected access vs. using private access in subclasses.

# 9.8

(Installment Calculator) Write a Java application that reads two values, the principal amount of a loan and the tenure of the loan from the user and calculates the monthly installment