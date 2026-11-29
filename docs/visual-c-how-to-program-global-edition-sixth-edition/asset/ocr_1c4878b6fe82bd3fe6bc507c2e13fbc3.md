```
hourly employee: Karen Price
social security number: 222-22-2222
hourly wage: $16.75
hours worked: 40.00
earned: $670.00
commission employee: Sue Jones
social security number: 333-33-3333
gross sales: $10,000.00
commission rate: 0.06
earned: $600.00
base-salaried commission employee: Bob Lewis
social security number: 444-44-4444
gross sales: $5,000.00
commission rate: .04
base salary: $300.00
new base salary with 10% increase is: $330.00
earned: $530.00
Employee 0 is a SalariedEmployee
Employee 1 is a HourlyEmployee
Employee 2 is a CommissionEmployee
Employee 3 is a BasePlusCommissionEmployee
```

Fig. 12.9 | Employee hierarchy test app. (Part 3 of 3).

# Assigning Derived-Class Objects to Base-Class References

Lines 33–34 create the List<Employee> named employees and initialize it with the SalariedEmployee, HourlyEmployee, CommissionEmployee and BasePlusCommissionEmployee created in lines 11–19. Each element of the List is an Employee variable. The derived-class objects can each be assigned to an element of employees, because a SalariedEmployee is an Employee, an HourlyEmployee is an Employee, a CommissionEmployee is an Employee and a BasePlusCommissionEmployee is an Employee. This is allowed even though Employee is an abstract class.

# Polymorphic Processing of Employees

Lines 39–56 iterate through employees and invoke methods toString and Earnings with Employee variable currentEmployee, which is assigned the reference of a different Employee during each iteration. The output illustrates that the appropriate methods for each class are indeed invoked. All calls to virtual methods toString and Earnings are resolved at execution time, based on the type of the object to which currentEmployee refers. This process is known as dynamic binding or late binding. For example, line 41 implicitly invokes method toString of the object to which currentEmployee refers. Only the methods of class Employee can be called via an Employee variable—and Employee includes class object’s methods, such as toString. (Section 11.7 discussed the methods that all classes inherit from class object.) A base-class reference can be used to invoke only methods that were originally declared in the base class or higher in the class hierarchy.

# Giving BasePlusCommissionEmployees 10% Raises

We perform special processing on BasePlusCommissionEmployee objects—as we encounter them, we increase their base salary by 10%. When processing objects polymorphically,