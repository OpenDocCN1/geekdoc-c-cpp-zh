
Java SE 8’s and Java SE 9’s interface enhancements make programming with interfaces appropriate for almost all cases in which you would have used abstract classes previously.

## Self-Review Exercises

- 10.1 Fill in the blanks in each of the following statements:
- a) If a class contains at least one abstract method, it’s a(n) ______ class.
- b) Classes from which objects can be instantiated are called ______ classes.
- c) ______ involves using a superclass variable to invoke methods on superclass and subclass objects, enabling you to “program in the general.”
- d) Methods that are not interface methods and that do not provide implementations must be declared using keyword ______.
- e) Casting a reference stored in a superclass variable to a subclass type is called ______.

- 10.2 State whether each of the statements that follow is true or false. If false, explain why.
- a) All methods in an abstract class must be declared as abstract methods.
- b) Invoking a subclass-only method through a subclass variable is not allowed.
- c) If a superclass declares an abstract method, a subclass must implement that method.
- d) An object of a class that implements an interface may be thought of as an object of that interface type.

- 10.3 (Java SE 8 and Java SE 9 interfaces) Fill in the blanks in each of the following statements:
- a) In Java SE 8, an interface may declare ______ —that is, public methods with concrete implementations that specify how an operation should be performed.
- b) As of Java SE 8, interfaces can include ______ helper methods.
- c) As of Java SE 8, any interfaces containing only one method is known as a(n) ______.
- d) As of Java SE 9, any interface may contain ______ instance and static methods.

## Answers to Self-Review Exercises

10.1 a) abstract. b) concrete. c) Polymorphism. d) abstract. e) downcasting.

10.2 a) False. An abstract class can include methods with implementations and abstract methods. b) False. Trying to invoke a subclass-only method with a superclass variable is not allowed. c) False. Only a concrete subclass must implement the method. d) True.

10.3 a) default methods. b) static. c) functional interface. d) private.

## Exercises

10.4 One instance of polymorphism is overloading. Discuss how overloading can allow you to program general methods that have the same name but achieve different functionality.

10.5 Explain how you would create an abstract class called encoder/decoder that serves as a superclass for specific encoder classes such as jpeg and mpeg. List some methods.

10.6 Give an example of a possible bad usage of polymorphism.

10.7 Discuss three proper ways in which you can assign superclass and subclass references to variables of superclass and subclass types.

10.8 Compare and contrast abstract classes and interfaces. Why would you use an abstract class? Why would you use an interface?

10.9 (Java SE 8 Interfaces) Explain how default methods enable you to add new methods to an existing interface without breaking the classes that implemented the original interface.

10.10 (Java SE 8 Interfaces) What is a functional interface?

10.11 (Java SE 8 Interfaces) Why is it useful to be able to add static methods to interfaces?

10.12 (Java SE 9 Interfaces) Why is it useful to be able to add private methods to interfaces?

10.13 (Payroll System Modification) Modify the payroll system of Figs. 10.4–10.9 to include private instance variable birthDate in class Employee. Use class Date of Fig. 8.7 to represent an employee’s birthday. Add get methods to class Date. Assume that payroll is processed once per month. Create an array of Employee variables to store references to the various employee objects. In a loop, calculate the payroll for each Employee (polymorphically), and add a $100.00 bonus to the person’s payroll amount if the current month is the one in which the Employee’s birthday occurs.

10.14 (Project: Shape Hierarchy) Implement the Shape hierarchy shown in Fig. 9.3. Each TwoDimensionalShape should contain method getArea to calculate the area of the two-dimensional shape. Each ThreeDimensionalShape should have methods getArea and getVolume to calculate the surface area and volume, respectively, of the three-dimensional shape. Create a program that uses an array of Shape references to objects of each concrete class in the hierarchy. The program should print a text description of the object to which each array element refers. Also, in the loop that processes all the shapes in the array, determine whether each shape is a TwoDimensionalShape or a ThreeDimensionalShape. If it’s a TwoDimensionalShape, display its area. If it’s a ThreeDimensionalShape, display its area and volume.

10.15 (Payroll System Modification) Modify the payroll system of Figs. 10.4–10.9 to include an additional Employee subclass PieceWorker that represents an employee whose pay is based on the number of pieces of merchandise produced. Class PieceWorker should contain private instance variables wage (to store the employee’s wage per piece) and pieces (to store the number of pieces produced). Provide a concrete implementation of method earnings in class PieceWorker that calculates the employee’s earnings by multiplying the number of pieces produced by the wage per piece. Create an array of Employee variables to store references to objects of each concrete class in the new Employee hierarchy. For each Employee, display its String representation and earnings.

10.16 (Accounts Payable System Modification) In this exercise, we modify the accounts payable application of Figs. 10.11–10.14 to include the complete functionality of the payroll application of Figs. 10.4–10.9. The application should still process two Invoice objects, but now should process one object of each of the four Employee subclasses. If the object currently being processed is a BasePlusCommissionEmployee, the application should increase the BasePlusCommissionEmployee’s base salary by 10%. Finally, the application should output the payment amount for each object. Complete the following steps to create the new application:
- a) Modify classes HourlyEmployee (Fig. 10.6) and CommissionEmployee (Fig. 10.7) to place them in the Payable hierarchy as subclasses of the version of Employee (Fig. 10.13) that implements Payable. [Hint: Change the name of method earnings to getPaymentAmount in each subclass so that the class satisfies its intended contract with interface Payable.]
- b) Modify class BasePlusCommissionEmployee (Fig. 10.8) such that it extends the version of class CommissionEmployee created in part (a).
- c) Modify PayableInterfaceTest (Fig. 10.14) to polymorphically process two Invoices, one SalariedEmployee, one HourlyEmployee, one CommissionEmployee and one BasePlusCommissionEmployee. First output a String representation of each Payable object. Next, if an object is a BasePlusCommissionEmployee, increase its base salary by 10%. Finally, output the payment amount for each Payable object.

10.17 (Recommended Project: Combining Composition and Inheritance) Exercise 9.16 asked you to remodel Chapter 9's CommissionEmployee–BasePlusCommissionEmployee inheritance hierarchy as a class Employee in which each Employee has a different CompensationModel object. In this exercise, reimplement Exercise 9.16's CompensationModel class as an interface that provides a public abstract method earnings that receives no parameters and returns a double. Then create the following classes that implement interface CompensationModel:
- a) SalariedCompensationModel—For Employees who are paid a fixed weekly salary, this class should contain a weeklySalary instance variable, and should implement method earnings to return the weeklySalary.
- b) HourlyCompensationModel—For Employees who are paid by the hour and receive overtime pay for all hours worked in excess of 40 hours per week, this class should contain wage and hours instance variables, and should implement method earnings based on the number of hours worked (see class HourlyEmployee's earnings method in Fig. 10.6).
- c) CommissionCompensationModel—For Employees who are paid by commission, this class should contain grossSales and commissionRate instance variables, and should implement method earnings to return grossSales * commissionRate.
- d) BasePlusCommissionCompensationModel—For Employees who are paid a base salary and commission, this class should contain instance variables grossSales, commissionRate and baseSalary and should implement earnings to return baseSalary + grossSales * commissionRate.

In your test application, create Employee objects with each of the CompensationModels described above, then display each Employee's earnings. Next, change each Employee's CompensationModel dynamically and redisplay each Employee's earnings.

4. We'd like to thank Brian Goetz, Oracle's Java Language Architect, for suggesting the class architecture we use in this exercise.

10.18 (Recommended Project: Implementing the Payable Interface) Modify class Employee from Exercise 10.17 so that it implements the Payable interface of Fig. 10.11. Replace the SalariedEmployee objects in the application of Fig. 10.14 with the Employee objects from Exercise 10.17 and demonstrate processing the Employee and Invoice objects polymorphically.

## Making a Difference

10.19 (CarbonFootprint Interface: Polymorphism) Using interfaces, as you learned in this chapter, you can specify similar behaviors for possibly disparate classes. Governments and companies worldwide are becoming increasingly concerned with carbon footprints (annual releases of carbon dioxide into the atmosphere) from factories burning various types of fuels for heat, vehicles burning fuels for power, and the like. Many scientists blame these greenhouse gases for the phenomenon called global warming. Create three small classes unrelated by inheritance—classes Building, Car and Bicycle. Give each class some unique appropriate attributes and behaviors that it does not have in common with other classes. Write an interface CarbonFootprint with a getCarbonFootprint method. Have each of your classes implement that interface, so that its getCarbonFootprint method calculates an appropriate carbon footprint for that class (check out a few websites that explain how to calculate carbon footprints). Write an application that creates objects of each of the three classes, places references to those objects in ArrayList<CarbonFootprint>, then iterates through the ArrayList, polymorphically invoking each object's getCarbonFootprint method. For each object, print some identifying information and the object's carbon footprint.
