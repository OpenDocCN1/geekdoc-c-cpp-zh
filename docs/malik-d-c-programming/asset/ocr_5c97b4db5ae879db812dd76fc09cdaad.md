parameter. On the other hand, if you overload + as a nonmember function, then you must pass both objects as parameters. When both objects are passed as parameters, the code may become somewhat clearer. So, either when following the restrictions on operator overloading, it is a matter of preference whether you overload + as a member or as a nonmember function. In the remainder of this chapter, if we overload an operator as a member function, we will leave it as an exercise for you to overload it as a nonmember function.

# Classes and Pointer Member Variables (Revisited)

Chapter 12 described the peculiarities of classes with pointer member variables. Now that we have discussed how to overload various operators, let us review the peculiarities of classes with pointer member variables, for the sake of completeness, and how to avoid them.

Recall that the only built-in operations on classes are assignment and member selection. The assignment operator provides a member-wise copy of the data. That is, the member variables of an object are copied into the corresponding member variables of another object of the same type. We have seen that this member-wise copy does not work well for classes with pointer member variables. Other problems that may arise with classes with pointer member variables relate to deallocating dynamic memory when an object goes out of scope and passing a class object as a parameter by value. To resolve these problems, classes with pointer member variables must:

+   1. Explicitly overload the assignment operator
+   2. Include the copy constructor
+   3. Include the destructor

# Operator Overloading: One Final Word

Next, we look at three examples that illustrate operator overloading. Before delving into these examples, you must remember the following: Suppose that an operator op is overloaded for a class—say, rectangleType. Whenever we use the operator op on objects of type rectangleType, the body of the function that overloads the operator op for the class rectangleType executes. Therefore, whatever code you put in the body of the function executes.

# PROGRAMMING EXAMPLE: clockType

![](bbox=[0.1, 0.79, 0.18, 0.86])

Chapter 10 defined a class clockType to implement the time of day in a program. We implemented the operations to print the time, increment the time, and compare the two times for equality using functions. This example redefines the class clockType. It also overloads the stream insertion and extraction operators for easy relational operators for comparisons, and the increment operator to increment the time by one second. The program that uses the class clockType requires the user to input the time in the form hr:min:sec.