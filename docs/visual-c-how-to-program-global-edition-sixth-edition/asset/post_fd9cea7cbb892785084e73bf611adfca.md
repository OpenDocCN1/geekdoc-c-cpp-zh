
that a derived-class method overrides a virtual or abstract base-class method. This modifier also *implicitly* declares the derived-class method virtual and allows it to be overridden in derived classes further down the inheritance hierarchy. Adding the keyword virtual to method Earnings’s declaration in Fig. 11.4, as in

```csharp
public virtual decimal Earnings()
```

eliminates the first compilation error in Fig. 11.8.

The compiler generates additional errors for line 42 of Fig. 11.8, because base class CommissionEmployee’s instance variables commissionRate and grossSales are private—derived class BasePlusCommissionEmployee’s methods are not allowed to access the base class’s private members. The compiler also issues errors at lines 49–50 in method ToString for the same reason. The errors in BasePlusCommissionEmployee could have been prevented by using the public properties inherited from class CommissionEmployee. For example, line 42, 49 and 50 could have invoked the get accessors of properties CommissionRate and GrossSales to access CommissionEmployee’s private instance variables commissionRate and grossSales, respectively.

## 11.4.4 CommissionEmployee–BasePlusCommissionEmployee Inheritance Hierarchy Using protected Instance Variables

To enable class BasePlusCommissionEmployee to directly access base-class instance variables grossSales and commissionRate, we can declare those members as protected in the base class. As we discussed in Section 11.1.3, a base class’s protected members are accessible to all derived classes of that base class. Class CommissionEmployee in this example is a modification of the version from Fig. 11.4 that declares its instance variables grossSales and commissionRate as

```csharp
protected decimal grossSales; // gross weekly sales
protected decimal commissionRate; // commission percentage
```

rather than private. We also declare the Earnings method virtual so that BasePlusCommissionEmployee can override the method. The rest of class CommissionEmployee in this example is identical to Fig. 11.4. The complete source code for class CommissionEmployee is included in this example’s project.

### Class BasePlusCommissionEmployee

Class BasePlusCommissionEmployee (Fig. 11.19) in this example extends the version of class CommissionEmployee with protected instance variables grossSales and commissionRate. Each BasePlusCommissionEmployee object contains these CommissionEmployee instance variables, which are inherited into BasePlusCommissionEmployee as protected members. As a result, directly accessing instance variables grossSales and commissionRate no longer generates compilation errors in methods Earnings and ToString. If another class extends BasePlusCommissionEmployee, the new derived class also inherits grossSales and commissionRate as protected members.

Class BasePlusCommissionEmployee does not inherit class CommissionEmployee’s constructor. However, class BasePlusCommissionEmployee’s constructor (lines 12–19) calls class CommissionEmployee’s constructor with a constructor initializer. Again, BasePlusCommissionEmployee’s constructor must explicitly call CommissionEmployee’s constructor, because CommissionEmployee does not provide a parameterless constructor that could be invoked implicitly.

```csharp
// Fig. 11.9: BasePlusCommissionEmployee.cs
// BasePlusCommissionEmployee inherits from CommissionEmployee and has
// access to CommissionEmployee's protected members.
using System;

public class BasePlusCommissionEmployee : CommissionEmployee
{
    private decimal baseSalary; // base salary per week

    // six-parameter derived-class constructor
    // public call to base class CommissionEmployee constructor
    public BasePlusCommissionEmployee(string firstName, string lastName,
        string socialSecurityNumber, decimal grossSales,
        decimal commissionRate, decimal baseSalary)
        : base(firstName, lastName, socialSecurityNumber,
            grossSales, commissionRate)
    {
        BaseSalary = baseSalary; // validates base salary
    }

    // property that gets and sets
    // BasePlusCommissionEmployee's base salary
    public decimal BaseSalary
    {
        get
        {
            return baseSalary;
        }
        set
        {
            if (value < 0) // validation
            {
                throw new ArgumentOutOfRangeException(nameof(value),
                    value, $"{nameof(BaseSalary)} must be >= 0");
            }

            baseSalary = value;
        }
    }

    // calculate earnings
    public override decimal Earnings() =>
        baseSalary + (commissionRate * grossSales);

    // return string representation of BasePlusCommissionEmployee
    public override string ToString() =>
        $"base-salaried commission employee: {FirstName} {LastName}\n" +
        $"social security number: {SocialSecurityNumber}\n" +
        $"gross sales: {grossSales:C}\n" +
        $"commission rate: {commissionRate:F2}\n" +
        $"base salary: {baseSalary}";
}
```

Fig. 11.9 BasePlusCommissionEmployee inherits from CommissionEmployee and has access to CommissionEmployee's protected members. (Part 1 of 2.)

Fig. 11.9 BasePlusCommissionEmployee inherits from CommissionEmployee and has access to CommissionEmployee's protected members. (Part 2 of 2).

### Testing Class BasePlusCommissionEmployee

The BasePlusCommissionEmployeeTest class in this example's project is identical to that of Fig. 11.7 and produces the same output, so we do not show the code here. Although the version of class BasePlusCommissionEmployee in Fig. 11.6 does not use inheritance and the version in Fig. 11.9 does, both classes provide the same functionality. The source code in Fig. 11.9 (52 lines) is considerably shorter than that in Fig. 11.6 (97 lines), because a large portion of the class's functionality is now inherited from CommissionEmployee—there's now only one copy of the CommissionEmployee functionality. This makes the code easier to maintain, modify and debug, because the code related to a CommissionEmployee exists only in that class.

### public vs. protected Data

We could have declared base class CommissionEmployee's instance variables grossSales and commissionRate as public to enable derived class BasePlusCommissionEmployee to access the base-class instance variables. However, declaring public instance variables is poor software engineering, because it allows unrestricted access to the instance variables by any of the class's clients, greatly increasing the chance of errors and inconsistencies. With protected instance variables, the derived class gets access to the instance variables, but classes that are not derived from the base class cannot access its variables directly.

### Problems with protected Instance Variables

In this example, we declared base-class instance variables as protected so that derived classes could access them. Inheriting protected instance variables enables you to directly access the variables in the derived class without invoking the set or get accessors of the corresponding property, thus violating encapsulation. In most cases, it's better to use private instance variables and access them via properties to encourage proper software engineering. Your code will be easier to maintain, modify and debug.

Using protected instance variables creates several potential problems. First, since the derived-class object can set an inherited variable's value directly without using a property's set accessor, a derived-class object can assign an invalid value to the variable. For example, if we were to declare CommissionEmployee's instance variable grossSales as protected, a derived-class object (e.g., BasePlusCommissionEmployee) could then directly assign a negative value to grossSales, making it invalid.

The second problem with protected instance variables is that derived-class methods are more likely to be written to depend on the base class's data implementation. In practice, derived classes should depend only on the base class's services (i.e., non-private methods and properties) and not on the base-class data implementation. With protected instance variables in the base class, we may need to modify all the derived classes of the base class if the base-class implementation changes. For example, if for some reason we were to change
