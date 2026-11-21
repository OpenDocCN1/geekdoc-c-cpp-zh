![](bbox=[0.203, 0.108, 0.646, 0.246])

# Figure 7-27 Output of CreateSomeEmployees2 program

When you pass an object to a method, you pass a reference. Therefore, any change made to an object parameter in a method also affects the object used as an argument in the calling method.

+   T T F
+   TWO TRUTHS AND A LIE: PASSING OBJECTS TO METHODS
+   1. You can pass objects to methods just as you can pass simple data types.
+   2. When you pass an object to a method, you pass a copy of the object used as an argument in the calling statement.
+   3. Any change made to an object parameter in a method also affects the object used as an argument in the calling method.

# USING OBJECT INITIALIZERS

An object initializer allows you to assign values to any accessible members or properties of a class at the time of instantiation without calling a constructor with parameters. For example, assuming an Employee class has been created with a public IdNumber property and a parameterless constructor, you can write an object initializer as follows:

```
Employee aWorker = new Employee {IdNumber = 101};
```

In this statement, 101 is assigned to the aWorker object's IdNumber property. The assignment is made within a pair of curly braces; no parentheses are used with the class name. When this statement executes, the parameterless, default constructor for the class is executed first, and then the object initializer assignment is made.

For example, Figure 7-28 shows an Employee class that contains properties for IdNumber and Salary and a default constructor that assigns a value to Salary. For demonstration purposes, the constructor displays the current object's ID number and salary. Figure 7-29 shows a program that instantiates one Employee object and displays its value, and Figure 7-30 shows the output. When the object is created in the shaded statement in Figure 7-29, the constructor executes,