```
BasePlusCommissionEmployee.java:47: error: firstName has private access in CommissionEmployee
"base-salaried commission employee", firstName, lastName,
^
BasePlusCommissionEmployee.java:47: error: lastName has private access in CommissionEmployee
"base-salaried commission employee", firstName, lastName,
^
BasePlusCommissionEmployee.java:48: error: socialSecurityNumber has private access in CommissionEmployee
"social security number", socialSecurityNumber,
^
BasePlusCommissionEmployee.java:49: error: grossSales has private access in CommissionEmployee
"gross sales", grossSales, "commission rate", commissionRate,
^
BasePlusCommissionEmployee.java:49: error: commissionRate has private access in CommissionEmployee
"gross sales", grossSales, "commission rate", commissionRate,
^
```

Fig. 9.8 | private superclass members cannot be accessed in a subclass. (Part 3 of 3.)

Only CommissionEmployee's public and protected members are directly accessible in the subclass. The CommissionEmployee constructor is not inherited. So, the public BasePlusCommissionEmployee services include its constructor (lines 7–20), public methods inherited from CommissionEmployee, and methods setBaseSalary (lines 23–29), getBaseSalary (line 32), earnings (lines 35–39) and toString (lines 42–51). Methods earnings and toString override the corresponding methods in class CommissionEmployee because their superclass versions do not properly calculate a BasePlusCommissionEmployee's earnings or return an appropriate String representation, respectively.

# A Subclass's Constructor Must Call Its Superclass's Constructor

Each subclass constructor must implicitly or explicitly call one of its superclass's constructors to initialize the instance variables inherited from the superclass. Lines 11–12 in BasePlusCommissionEmployee's six-argument constructor (lines 7–20) explicitly call class CommissionEmployee's five-argument constructor (declared at lines 12–33 of Fig. 9.4) to initialize the superclass portion of a BasePlusCommissionEmployee object (i.e., variables firstName, lastName, socialSecurityNumber, grossSales and commissionRate). We do this by using the superclass constructor syntax—keyword super, followed by a set of parentheses containing the superclass constructor arguments, which are used to initialize the superclass instance variables firstName, lastName, socialSecurityNumber, grossSales and commissionRate, respectively. The explicit superclass constructor call in lines 11–12 of Fig. 9.8 must be the first statement in the constructor's body.

If BasePlusCommissionEmployee's constructor did not invoke the superclass's constructor explicitly, the compiler would attempt to insert a call to the superclass's default or no-argument constructor. Class CommissionEmployee does not have such a constructor, so the compiler would issue an error. When a superclass contains a no-argument constructor, you can use super() to call that constructor explicitly, but this is rarely done.