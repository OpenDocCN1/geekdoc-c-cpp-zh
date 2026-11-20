```
"gross sales", grossSales, "commission rate", commissionRate,
"base salary", baseSalary);
}
}
```

Fig. 9.9 | BasePlusCommissionEmployee inherits protected instance variables from CommissionEmployee. (Part 2 of 2)

# A Subclass Object Contains the Instance Variables of All of Its Superclasses

When you create a BasePlusCommissionEmployee, it contains all instance variables declared in the class hierarchy to point—that is, those from classes Object (which does not have instance variables), CommissionEmployee and BasePlusCommissionEmployee. Class BasePlusCommissionEmployee does not inherit CommissionEmployee’s constructor, but explicitly invokes it (lines 12–13) to initialize the BasePlusCommissionEmployee’s instance variables inherited from CommissionEmployee. Similarly, CommissionEmployee’s constructor implicitly calls class Object’s constructor. BasePlusCommissionEmployee’s constructor must explicitly call CommissionEmployee’s constructor because CommissionEmployee does not have a no-argument constructor that could be invoked implicitly.

# Testing Class BasePlusCommissionEmployee

Class BasePlusCommissionEmployeeTest for this example is identical to that of Fig. 9.7 and produces the same output, so we do not show it here. Although the version of class BasePlusCommissionEmployee in Fig. 9.6 does not use inheritance and the version in Fig. 9.9 does, both classes provide the same functionality. The source code in Fig. 9.9 (51 lines) is considerably shorter than that in Fig. 9.6 (103 lines), because most of the class’s functionality is now inherited from CommissionEmployee—there’s now only one copy of the CommissionEmployee functionality. This makes the code easier to maintain, modify and debug, because the code related to a CommissionEmployee exists only in that class.

# Notes on Using protected Instance Variables

In this example, we declared superclass instance variables as protected so that subclasses could access them. Inheriting protected instance variables enables direct access to the variables by subclasses. In most cases, however, it’s better to use private instance variables to encourage proper software engineering. Your code will be easier to maintain, modify and debug.

Using protected instance variables creates several potential problems. First, the subclass object can set an inherited variable’s value directly without using a set method. Therefore, a subclass object can assign an invalid value to the variable, possibly leaving the object in an inconsistent state. For example, if we were to declare CommissionEmployee’s instance variable grossSales as protected, a subclass object (e.g., BasePlusCommissionEmployee) could then assign a negative value to grossSales.

Another problem with using protected instance variables is that subclass methods are more likely to be written so that they depend on the superclass’s data implementation. In practice, subclasses should depend only on the superclass’s services (i.e., non-private methods) and not on the superclass data implementation. With protected instance variables in the superclass, we may need to modify all the subclasses of the superclass if the superclass implementation changes. For example, if for some reason we were to change the