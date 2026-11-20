objects polymorphically, we typically do not need to worry about the specifics, but to adjust the base salary, we do have to determine the specific type of Employee object at execution time. Line 46 uses the instanceof operator to determine whether a particular Employee object’s type is BasePlusCommissionEmployee. The condition in line 46 is true if the object referenced by currentEmployee is a BasePlusCommissionEmployee. This would also be true for any object of a BasePlusCommissionEmployee subclass because of the is-a relationship a subclass has with its superclass. Lines 49–50 downcast currentEmployee from type Employee to type BasePlusCommissionEmployee—this cast is allowed only if the object has an is-a relationship with BasePlusCommissionEmployee. The condition at line 46 ensures that this is the case. This cast is required if we’re to invoke subclass methods BasePlusCommissionEmployee methods getBaseSalary and setBaseSalary on the current Employee object—as you’ll see momentarily, attempting to invoke a subclass-only method directly on a superclass reference is a compilation error.

**Common Programming Error 10.3**
Assigning a superclass variable to a subclass variable is a compilation error.

**Common Programming Error 10.4**
When downcasting a reference, a ClassCastException occurs if the referenced object at execution time does not have an is-a relationship with the type specified in the cast operator.

If the instanceof expression in line 46 is true, lines 49–56 perform the special processing required for the BasePlusCommissionEmployee object. Using BasePlusCommissionEmployee variable employee, line 52 invokes subclass-only methods getBaseSalary and setBaseSalary to retrieve and update the employee’s base salary with the 10% raise.

# Calling earnings Polymorphically

Lines 59–60 invoke method earnings on currentEmployee, which polymorphically calls the appropriate subclass object’s earnings method. Obtaining the earnings of the salaried Employee, HourlyEmployee and CommissionEmployee polymorphically in lines 59–60 produces the same results as obtaining these employees’ earnings individually in lines 20–25. The earnings amount obtained for the BasePlusCommissionEmployee in lines 59–60 is higher than that obtained in lines 26–28, due to the 10% increase in its base salary.

# Getting Each Employee’s Class Name

Lines 64–67 display each employee’s type as a String. Every object knows its own class and can access this information through the getClass method, which all classes inherit from class Object. Method getClass returns an object of type Class (from package java.lang), which contains information about the object’s type, including its class name. Line 66 invokes getClass on the current object to get its class. The result of the getClass call is used to invoke getName to get the object’s class name.

# Avoiding Compilation Errors with Downcasting

In the previous example, we avoided several compilation errors by downcasting an Employee variable to a BasePlusCommissionEmployee variable in lines 49–50. If you remove the cast operator (BasePlusCommissionEmployee) from line 50 and attempt to assign Em-