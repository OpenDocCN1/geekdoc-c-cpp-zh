
## 11.4 Relationship between Base Classes and Derived Classes

```csharp
6 public class BasePlusCommissionEmployee
7 {
8     public string FirstName { get; }
9     public string LastName { get; }
10    public string SocialSecurityNumber { get; }
11    private decimal grossSales; // gross weekly sales
12    private decimal commissionRate; // commission percentage
13    private decimal baseSalary; // base salary per week
14
15    // six-parameter constructor
16    public BasePlusCommissionEmployee(string firstName, string lastName,
17        string socialSecurityNumber, decimal grossSales,
18        decimal commissionRate, decimal baseSalary)
19    {
20        // implicit call to object constructor occurs here
21        FirstName = firstName;
22        LastName = lastName;
23        SocialSecurityNumber = socialSecurityNumber;
24        GrossSales = grossSales; // validates gross sales
25        CommissionRate = commissionRate; // validates commission rate
26        BaseSalary = baseSalary; // validates base salary
27    }
28
29    // property that gets and sets gross sales
30    public decimal GrossSales
31    {
32        get
33        {
34            return grossSales;
35        }
36        set
37        {
38            if (value < 0) // validation
39            {
40                throw new ArgumentOutOfRangeException(nameof(value),
41                    value, $"{nameof(GrossSales)} must be >= 0");
42            }
43
44            grossSales = value;
45        }
46    }
47
48    // property that gets and sets commission rate
49    public decimal CommissionRate
50    {
51        get
52        {
53            return commissionRate;
54        }
55        set
56        {
            if (value <= 0 || value > 1) // validation
            {
                throw new ArgumentOutOfRangeException(nameof(value),
                    value, $"{nameof(CommissionRate)} must be > 0 and < 1");
            }

            commissionRate = value;
        }
    }

    // property that gets and sets BasePlusCommissionEmployee's base salary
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
    public decimal Earnings() =>
        baseSalary + (commissionRate * grossSales);

    // return string representation of BasePlusCommissionEmployee
    public override string ToString() =>
        $"base-salaried commission employee: {FirstName} {LastName}\n" +
        $"social security number: {SocialSecurityNumber}\n" +
        $"gross sales: {grossSales:C}\n" +
        $"commission rate: {commissionRate:F2}\n" +
        $"base salary: {baseSalary:C}";
}
```

Fig. 11.6 | BasePlusCommissionEmployee class represents an employee that receives a base salary in addition to a commission. (Part 3 of 3).

BasePlusCommissionEmployee's attributes include public, getter-only, auto-implemented properties for the FirstName, LastName and SocialSecurityNumber, and private instance variables for the grossSales, commissionRate and baseSalary. The class provides

- a constructor (lines 16–27)
- public properties (lines 30–84) for manipulating the grossSales, commissionRate and baseSalary, and
- expression-bodied methods Earnings (lines 87–88) and ToString (lines 91–96).

Instance variables grossSales, commissionRate and baseSalary are private, so objects of other classes cannot directly access these variables. The set accessors of properties GrossSales, CommissionRate and BaseSalary validate their arguments before assigning the values to instance variables grossSales, commissionRate and baseSalary, respectively.

BasePlusCommissionEmployee's variables, properties and methods encapsulate all the necessary features of a base-salaried commission employee. Note the similarity between this class and class CommissionEmployee (Fig. 11.4)—in this example, we do not yet exploit that similarity.

Class BasePlusCommissionEmployee does not specify that it extends object with the syntax ': object' in line 6, so the class implicitly extends object. Also, class CommissionEmployee's constructor (lines 14–24 of Fig. 11.4), class BasePlusCommissionEmployee's constructor invokes class BasePlusCommissionEmployee object's default constructor implicitly, as noted in the comment in line 20 of Fig. 11.6.

Class BasePlusCommissionEmployee's Earnings method (lines 87–88) computes the earnings of a base-salaried commission employee. Line 88 adds the employee's base salary to the product of the commission rate and the gross sales, and returns the result.

Class BasePlusCommissionEmployee overrides object method ToString (lines 91–96) to return a string containing the BasePlusCommissionEmployee's information. Once again, we use format specifier C to format the gross sales and base salary as currency and format specifier F2 to format the commission rate with two digits of precision to the right of the decimal point.

### Class BasePlusCommissionEmployeeTest

Figure 11.7 tests class BasePlusCommissionEmployee. Lines 10–11 instantiate a BasePlusCommissionEmployee object and pass "Bob", "Lewis", "333-33-3333", 5000.00M, .04M and 300.00M to the constructor as the first name, last name, social security number, gross sales, commission rate and base salary, respectively. Lines 16–24 use BasePlusCommissionEmployee's properties and methods to retrieve the values of the object's instance variables and calculate the earnings for output. Line 26 invokes the object's BaseSalary property to change the base salary. Property BaseSalary's set accessor (Fig. 11.6, lines 68–84) ensures that instance variable baseSalary is not assigned a negative value, because an employee's base salary cannot be negative. Lines 30–31 of Fig. 11.7 invoke the object's ToString method implicitly and invoke the object's Earnings method.

```csharp
// Fig. 11.7: BasePlusCommissionEmployeeTest.cs
// Testing class BasePlusCommissionEmployee.
using System;

class BasePlusCommissionEmployeeTest
{
   static void Main()
   {
      // instantiate BasePlusCommissionEmployee object
      var employee = new BasePlusCommissionEmployee("Bob", "Lewis",
         "333-33-3333", 5000.00M, .04M, 300.00M);

      // display BasePlusCommissionEmployee's data
      Console.WriteLine(
         "Employee information obtained by properties and methods: \n");
      Console.WriteLine($"First name is {employee.FirstName}");
      Console.WriteLine($"Last name is {employee.LastName}");
      Console.WriteLine(
         $"Social security number is {employee.SocialSecurityNumber}");
      Console.WriteLine(
         $"Gross sales are {employee.GrossSales:C}");
      Console.WriteLine(
         $"Commission rate is {employee.CommissionRate:F2}");
      Console.WriteLine($"Earnings are {employee.Earnings:C}");
      Console.WriteLine($"Base salary is {employee.BaseSalary:C}");
      employee.BaseSalary = 1000.00M; // set base salary
      Console.WriteLine(
         "\nUpdated employee information obtained by ToString:\n");
      Console.WriteLine(employee);
      Console.WriteLine($"earnings: {employee.Earnings:C}");
   }
}
```

Employee information obtained by properties and methods:
First name is Bob
Last name is Lewis
Social security number is 333-33-3333
Gross sales are $5,000.00
Commission rate is 0.04
Earnings are $500.00
Base salary is $300.00

Updated employee information obtained by ToString:

base-salaried commission employee: Bob Lewis
social security number: 333-33-3333
gross sales: $5,000.00
commission rate: 0.04
base salary: $300.00
earnings: $1,200.00

### Fig. 11.7 | Testing class BasePlusCommissionEmployee. (Part 2 of 2)

## Code Duplication

Much of the code for class BasePlusCommissionEmployee (Fig. 11.6) is similar, or identical, to that of class CommissionEmployee (Fig. 11.4). For example, in class BasePlusCommissionEmployee, properties FirstName, LastName and SocialSecurityNumber are identical to those of class CommissionEmployee. Classes CommissionEmployee and BasePlusCommissionEmployee also both contain private instance variables commissionRate and grossSales, as well as identical properties to manipulate these variables. In addition, the BasePlusCommissionEmployee constructor is almost identical to that of class CommissionEmployee, except that BasePlusCommissionEmployee's constructor also sets the BaseSalary.
