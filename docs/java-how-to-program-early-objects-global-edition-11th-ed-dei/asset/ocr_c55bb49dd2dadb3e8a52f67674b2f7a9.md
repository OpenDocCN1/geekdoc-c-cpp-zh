calls CommissionEmployee's earnings method. However, changing the CommissionCommissionModel's earnings implementation does not affect class BasePlusCommission-CommissionModel, because these classes are not tightly coupled by inheritance.

# Flexibility if Employees are Promoted

Interface-based composition is more flexible than Section 10.5's class hierarchy if an Employee gets promoted. Class Employee can provide a setCompensationModel method that receives a CommissionModel and assigns it to the Employee's composed Compensation-Model variable. When an Employee gets promoted, you simply set setCompensation-Model to replace the Employee's existing CompensationModel object with an appropriate new one. To promote an employee using Section 10.5's Employee hierarchy, you'd need to change the employee's type by creating a new object of the appropriate class and moving data from the old object into the new one. Exercise 10.17 asks you to reimplement Exercise 9.16 using interface CompensationModel as described in this section.

# Flexibility if Employees Acquire New Capabilities

Using composition and interfaces also is more flexible than Section 10.5's class hierarchy for enhancing class Employee. Let's assume we decide to support retirement plans (such as 401Ks and IRAs). We could say that every Employee has a RetirementPlan and define interface RetirementPlan with a makeRetirementDeposit method. Then, we can provide appropriate implementations for various retirement-plan types.

# 10.14 (Optional) GUI and Graphics Case Study: Drawing with Polymorphism

You may have noticed in the drawing program created in GUI and Graphics Case Study Exercise 8.2 that shape classes have many similarities. Using inheritance, we can “factor out” the common features from classes MyLine, MyRectangle and MyOval and place them in a single shape superclass. Then, using variables of the superclass type, we can manipulate shape objects polymorphically. Removing the redundant code will result in a smaller, more flexible program that’s easier to maintain.

# GUI and Graphics Case Study Exercises

# 10.1

Modify the MyLine, MyOval and MyRectangle classes of GUI and Graphics Case Study Exercise 8.2 to create the class hierarchy in Fig. 10.16. Classes of the MyShape hierarchy should be “smart” classes that know how to draw themselves (if provided with a GraphicsContext object that tells them where to draw). Once the program creates an object from this hierarchy, it can manipulate it polymorphically for the rest of its lifetime as a MyShape.

In your solution, class MyShape in Fig. 10.16 must be abstract. Since MyShape represents any shape in general, you cannot implement a drawing method without knowing specifically what shape it is. The data representing the coordinates and color of the shapes in the hierarchy should be declared as private instance variables of class MyShape. In addition to the common data, class MyShape should declare the following methods:

+   a) A no-argument constructor that sets all the coordinates of the shape to 0 and the stroke color to Color.BLACK.

+   b) A constructor that initializes the coordinates and stroke color to the values of the arguments supplied.