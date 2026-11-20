
names of instance variables firstName and lastName to first and last, then we would have to do so for all occurrences in which a subclass directly references superclass instance variables firstName and lastName. Such a class is said to be fragile or brittle, because a small change in the superclass can "break" subclass implementation. You should be able to change the superclass implementation while still providing the same services to the subclasses. Of course, if the superclass services change, we must reimplement our subclasses. A third problem is that a class's protected members are visible to all classes in the same package as the class containing the protected members. This is not always desirable.

### Software Engineering Observation 9.7
Use the protected access modifier when a subclass should provide a method only to its subclasses and other classes in the same package, but not to other clients.

### Software Engineering Observation 9.8
Declaring superclass instance variables private (as opposed to protected) enables the superclass implementation of these instance variables to change without affecting subclass implementations.

### Error-Prevention Tip 9.2
Avoid protected instance variables. Instead, include non-private methods that access private instance variables. This will help ensure that objects of the class maintain consistent states.

## 9.4.5 CommissionEmployee-BasePlusCommissionEmployee Inheritance Hierarchy Using private Instance Variables

Let's reexamine our hierarchy once more, this time using good software engineering practices.

### Class CommissionEmployee

Class CommissionEmployee (Fig. 9.10) declares instance variables firstName, lastName, socialSecurityNumber, grossSales and commissionRate as private (lines 5-9) and provides public methods getFirstName, getLastName, getSocialSecurityNumber, setGrossSales, getGrossSales, setCommissionRate, getCommissionRate, earnings and toString for manipulating these values. Methods earnings (lines 70-72) and toString (lines 75-82) use the class's get methods to obtain the values of its instance variables. If we decide to change the names of the instance variables, the earnings and toString declarations will not require modification—only the bodies of the get and set methods that directly manipulate the instance variables will need to change. These changes occur solely within the superclass—no changes to the subclass are needed. Localizing the effects of changes like this is a good software engineering practice.

```java
// Fig. 9.10: CommissionEmployee.java
// CommissionEmployee class uses methods to manipulate its
// private instance variables.
```

Fig. 9.10 | CommissionEmployee class uses methods to manipulate its private instance variables. (Part 1 of 3.)

```java
public class CommissionEmployee {
    private final String firstName;
    private final String lastName;
    private final String socialSecurityNumber;
    private double grossSales; // gross weekly sales
    private double commissionRate; // commission percentage

    // five-argument constructor
    public CommissionEmployee(String firstName, String lastName,
        String socialSecurityNumber, double grossSales,
        double commissionRate) {
        // implicit call to Object constructor occurs here

        // if grossSales is invalid throw exception
        if (grossSales < 0.0) {
            throw new IllegalArgumentException("Gross sales must be >= 0.0");
        }

        // if commissionRate is invalid throw exception
        if ((commissionRate < 0.0) || (commissionRate > 1.0)) {
            throw new IllegalArgumentException(
                "Commission rate must be > 0.0 and < 1.0");
        }

        this.firstName = firstName;
        this.lastName = lastName;
        this.socialSecurityNumber = socialSecurityNumber;
        this.grossSales = grossSales;
        this.commissionRate = commissionRate;
    }

    // return first name
    public String getFirstName() { return firstName; }

    // return last name
    public String getLastName() { return lastName; }

    // return social security number
    public String getSocialSecurityNumber() { return socialSecurityNumber; }

    // set gross sales amount
    public void setGrossSales(double grossSales) {
        if (grossSales < 0.0) {
            throw new IllegalArgumentException("Gross sales must be >= 0.0");
        }

        this.grossSales = grossSales;
    }

    // return gross sales amount
    public double getGrossSales() { return grossSales; }
}
```

Fig. 9.10 | CommissionEmployee class uses methods to manipulate its private instance variables. (Part 2 of 3.)

```java
// set commission rate
public void setCommissionRate(double commissionRate) {
    if (commissionRate < 0.0 || commissionRate >= 1.0) {
        throw new IllegalArgumentException(
            "Commission rate must be > 0.0 and < 1.0");
    }

    this.commissionRate = commissionRate;
}

// return commission rate
public double getCommissionRate() { return commissionRate; }

// calculate earnings
public double earnings() {
    return getCommissionRate() * getGrossSales();
}

// return String representation of CommissionEmployee object
@Override
public String toString() {
    return String.format("%s: %s%n%s: %n%s: %.2f",
        "commission employee", getFirstName(), getLastName(),
        "social security number", getSocialSecurityNumber(),
        "gross sales", getGrossSales(),
        "commission rate", getCommissionRate());
}
```

Fig. 9.10 | CommissionEmployee class uses methods to manipulate its private instance variables. (Part 3 of 3.)

### Class BasePlusCommissionEmployee

Subclass BasePlusCommissionEmployee (Fig. 9.11) inherits CommissionEmployee's non-private methods and can access (in a controlled way) the private superclass members via those methods. Class BasePlusCommissionEmployee has several changes that distinguish it from Fig. 9.9. Methods earnings (lines 36-37 of Fig. 9.11) and toString (lines 40-44) each invoke method getBaseSalary to obtain the base salary value, rather than accessing baseSalary directly. If we decide to rename instance variable baseSalary, only the bodies of method setBaseSalary and getBaseSalary will need to change.

```java
// Fig. 9.11: BasePlusCommissionEmployee.java
// BasePlusCommissionEmployee class inherits from CommissionEmployee
// and accesses the superclass's private data via inherited
// public methods.
public class BasePlusCommissionEmployee extends CommissionEmployee {
   private double baseSalary; // base salary per week
```

Fig. 9.11 | BasePlusCommissionEmployee class inherits from CommissionEmployee and accesses the superclass's private data via inherited public methods. (Part 1 of 2.)

```java
// six-argument constructor
public BasePlusCommissionEmployee(String firstName, String lastName,
   String socialSecurityNumber, double grossSales,
   double commissionRate, double baseSalary) {
   super(firstName, lastName, socialSecurityNumber,
      grossSales, commissionRate);

   // if baseSalary is invalid throw exception
   if (baseSalary < 0.0) {
      throw new IllegalArgumentException("Base salary must be >= 0.0");
   }

   this.baseSalary = baseSalary;
}

// set base salary
public void setBaseSalary(double baseSalary) {
   if (baseSalary < 0.0) {
      throw new IllegalArgumentException("Base salary must be >= 0.0");
   }

   this.baseSalary = baseSalary;
}

// return base salary
public double getBaseSalary() { return baseSalary; }

// calculate earnings
@Override
public double earnings() { return getBaseSalary() + super.earnings(); }

// return String representation of BasePlusCommissionEmployee
@Override
public String toString() {
   return String.format("%s %s%n%s: %.2f", "base-salaried",
      super.toString(), "base salary", getBaseSalary());
}
}
```

Fig. 9.11 | BasePlusCommissionEmployee class inherits from CommissionEmployee and accesses the superclass's private data via inherited public methods. (Part 2 of 2)

### Class BasePlusCommissionEmployee's earnings Method

Method earnings (lines 36-37) overrides class CommissionEmployee's earnings method (Fig. 9.10, lines 70-72) to calculate a base-salaried commission employee's earnings. The new version specifies the portion of the earnings based on commission alone by calling CommissionEmployee's earnings method with super.earnings() (line 37 of Fig. 9.11), then adds the base salary to this value to calculate the total earnings. Note the syntax used to invoke an overridden superclass method from a subclass—place the keyword super and a dot (.) before the superclass method name. This method invocation is a good software engineering practice—if a method performs all or some of the actions needed by another method, call that method rather than duplicate its code. By having BasePlusCom-
