![](bbox=[0.1, 0.13, 0.88, 0.38])

Figure 3.5 The TwoDobjcts Display

Of course, the functions of the same name act differently because they are applied to objects of the two different classes. Objects of the CRectangles class invoke the CRectangles member functions and objects of the CCircles class invoke its member functions. Figure 3.5 shows the TwoDobjcts window after execution of the program.

# 3.5 An Example of Derived Classes

Interrelated classes offer great flexibility and advantages in organizing computer programs and permitting the sharing and coordination of member variables and member functions between classes. When we begin to develop Windows programs in Chapter 4, you will see many examples of these ideas. For the moment, let's consider an initial example which uses a base class and derived classes and illustrates the concept of the “virtual function”. In this case, we return to our rectangles and circles recognizing that they are two different geometric objects of two dimensions. This example demonstrates a program organization that allows them to be treated either independently as rectangle objects and circle objects or in a unified way as “TwoDobjs”.