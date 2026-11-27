# 15.2 Polymorphism and Virtual Member Functions

Virtual functions allow the most specific version of a member function in an inheritance hierarchy to be selected for execution. Virtual functions make polymorphism possible.

![](bbox=[0.05, 0.2, 0.15, 0.28])

# Polymorphism

A piece of code is said to be polymorphic if executing the code with different types of data produces different behavior. For example, a function would be called polymorphic if it could accept objects of many different types of parameters.

To illustrate polymorphism, consider the following program. The program creates an array of pointers to Person objects of type Person*. The program then invokes the names in all the Person objects using the same code. Because an array can only hold elements of one type, we must use an array of pointers to the base class.

Program 15-2