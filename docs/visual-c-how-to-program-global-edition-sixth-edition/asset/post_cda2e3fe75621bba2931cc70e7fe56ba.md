
The other additions to class BasePlusCommissionEmployee are private instance variable baseSalary and public property BaseSalary. Class BasePlusCommissionEmployee's Earnings method is nearly identical to that of class CommissionEmployee, except that class BasePlusCommissionEmployee's Earnings also adds the baseSalary. Similarly, class BasePlusCommissionEmployee's ToString method is nearly identical to that of class CommissionEmployee, except that BasePlusCommissionEmployee's ToString also formats the value of instance variable baseSalary as currency.

We literally copied the code from class CommissionEmployee and pasted it into class BasePlusCommissionEmployee, then modified class BasePlusCommissionEmployee to include a base salary and methods and properties that manipulate the base salary. This “copy-and-paste” approach is error prone and time consuming. Worse yet, it can spread many physical copies of the same code throughout a system, creating a code-maintenance nightmare. Is there a way to “absorb” the members of one class in a way that makes them part of other classes without copying code? In the next several examples we answer this question, using a more elegant approach to building classes—namely, inheritance.

**Error-Prevention Tip 11.1**
Copying and pasting code from one class to another can spread errors across multiple source-code files. To avoid duplicating code (and possibly errors) in situations where you want one class to “absorb” the members of another class, use inheritance rather than the “copy-and-paste” approach.

**Software Engineering Observation 11.3**
With inheritance, the common members of all the classes in the hierarchy are declared in a base class. When changes are required for these common features, you need to make the changes only in the base class—derived classes then inherit the changes. Without inheritance, changes would need to be made to all the source-code files that contain a copy of the code in question.

## 11.4.3 Creating a CommissionEmployee—BasePlusCommissionEmployee Inheritance Hierarchy

Now we declare class BasePlusCommissionEmployee (Fig. 11.8), which extends (inherits from) class CommissionEmployee (Fig. 11.4).1 A BasePlusCommissionEmployee object is a CommissionEmployee (because inheritance passes on the capabilities of class CommissionEmployee), but class BasePlusCommissionEmployee also has instance variable baseSalary (Fig. 11.8, line 7). The colon (:) in line 5 of the class declaration indicates inheritance. As a derived class, BasePlusCommissionEmployee inherits CommissionEmployee’s members and can access only those that are non-private. CommissionEmployee’s constructor is not inherited. Thus, the public services of BasePlusCommissionEmployee include its constructor (lines 11–18), public methods and properties inherited from class CommissionEmployee, property BaseSalary (lines 22–38), method Earnings (lines 41–42) and method ToString (lines 45–51). We’ll explain the errors in Fig. 11.8 momentarily.

```
1 // Fig. 11.8: BasePlusCommissionEmployee.cs
2 // BasePlusCommissionEmployee inherits from CommissionEmployee.
3 using System;
4
5 public class BasePlusCommissionEmployee : CommissionEmployee
6 {
7    private decimal baseSalary; // base salary per week
8
9    // six-parameter derived-class constructor
10   // with call to base class CommissionEmployee constructor
11   public BasePlusCommissionEmployee( string firstName, string lastName,
12      string socialSecurityNumber, decimal grossSales,
13      decimal commissionRate, decimal baseSalary)
14   : base( firstName, lastName, socialSecurityNumber,
15      grossSales, commissionRate)
16   {
17      BaseSalary = baseSalary; // validates base salary
18   }
19
20   // property that gets and sets
21   // BasePlusCommissionEmployee's base salary
22   public decimal BaseSalary
23   {
24      get
25      {
26         return baseSalary;
27      }
28
29      set
30      {
31         if ( value < 0 ) // validation
32         {
33            throw new ArgumentOutOfRangeException( nameof( value),
34               value, $"{nameof( BaseSalary)} must be >= 0");
35         }
36
37         baseSalary = value;
38      }
39   }
40
41   // calculate earnings
42   public override decimal Earnings() =>
43      baseSalary + ( commissionRate * GrossSales);
44
45   // return string representation of BasePlusCommissionEmployee
46   public override string ToString() =>
47      $"\nbase-salaried commission employee: {FirstName} {LastName}\n" +
48      $"social security number: {SocialSecurityNumber}\n" +
49      $"gross sales: {GrossSales:C}\n" +
50      $"commission rate: {CommissionRate:F2}\n" +
51      $"base salary: {BaseSalary}";
52 }
```

| Code | Description | File | Line |
| --- | --- | --- | --- |
| CS0266 | 'BasePlusCommissionEmployee.Earnings()': cannot override inherited member 'CommissionEmployee.Earnings()' because it is not marked virtual, abstract, or override. | BasePlusCommissionEmployee.cs | 41 |
| CS0122 | 'CommissionEmployee.commissionRate' is inaccessible due to its protection level | BasePlusCommissionEmployee.cs | 42 |
| CS0122 | 'CommissionEmployee.commissionRate' is inaccessible due to its protection level | BasePlusCommissionEmployee.cs | 50 |
| CS0122 | 'CommissionEmployee.grossSales' is inaccessible due to its protection level | BasePlusCommissionEmployee.cs | 42 |
| CS0122 | 'CommissionEmployee.grossSales' is inaccessible due to its protection level | BasePlusCommissionEmployee.cs | 49 |
| CS0122 | Type or namespace definition, or end-of-file expected | BasePlusCommissionEmployee.cs | 53 |

### Fig. 11.8 | BasePlusCommissionEmployee inherits from CommissionEmployee. (Part 2 of 2.)

### A Derived Class's Constructor Must Call Its Base Class's Constructor

Each derived-class constructor must implicitly or explicitly call its base-class constructor to ensure that the instance variables inherited from the base class are initialized properly. BasePlusCommissionEmployee's six-parameter constructor explicitly calls class CommissionEmployee's five-parameter constructor to initialize the CommissionEmployee portion of a BasePlusCommissionEmployee object—that is, the FirstName, LastName, SocialSecurityNumber, GrossSales and CommissionRate.

Lines 14–15 in BasePlusCommissionEmployee's constructor invoke CommissionEmployee's constructor (declared at lines 12–24 of Fig. 11.4) via a constructor initializer. In Section 10.5, we used a constructor initializer with keyword this to call an overloaded constructor in the same class. Line 14 of Fig. 11.8 uses a constructor initializer with keyword base to invoke the base-class constructor, passing arguments to initialize the base class's corresponding properties that were inherited into the derived-class object. If base-class CommissionEmployee's constructor did not invoke CommissionEmployee's constructor explicitly, C# would attempt to invoke CommissionEmployee's parameterless or default constructor implicitly. CommissionEmployee does not have such a constructor, so the compiler would issue an error.

> **Common Programming Error 11.2**
> A compilation error occurs if a derived-class constructor calls one of its base-class constructors with arguments that do not match the number and types of parameters specified in one of the base-class constructor declarations.

### BasePlusCommissionEmployee Method Earnings

Lines 41–42 of Fig. 11.8 declare method Earnings using keyword override to override the CommissionEmployee's Earnings method, as we did with method ToString in previous examples. Line 41 causes the first compilation error shown in Fig. 11.8, indicating that we cannot override the base class's Earnings method because it was not explicitly "marked virtual, abstract, or override." The virtual and abstract keywords indicate that a base-class method can be overridden in derived classes.2 The override modifier declares

2. As you'll learn in Section 12.4, abstract methods are implicitly virtual.
