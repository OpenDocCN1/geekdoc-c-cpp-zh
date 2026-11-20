mployee variable currentEmployee directly to BasePlusCommissionEmployee variable em- ployee, you’ll receive an “incompatible types” compilation error. This error indicates that the attempt to assign the reference of superclass object currentEmployee to subclass variable employee is not allowed. The compiler prevents this assignment because a CommissionEmployee is not a BasePlusCommissionEmployee—the is-a relationship applies only between the subclass and its superclasses, not vice versa.

Similarly, if lines 52 and 56 used superclass variable currentEmployee to invoke sub- class methods getBaseSalary and setBaseSalary, we’d receive “cannot find symbol” compilation errors at those lines. Attempting to invoke subclass-only methods via a superclass variable is not allowed—even though lines 52 and 56 execute only if instanceOf in line 46 returns true to indicate that currentEmployee holds a reference to a BasePlusCommissionEmployee object. Using a superclass Employee variable, we can invoke only methods found in class Employee—earnings, toString and Employee’s get and set methods.

> Software Engineering Observation 10.5 Although the actual method that’s called depends on the runtime type of the object to which a variable refers, a variable can be used to invoke only those methods that are members of that variable’s type, which the compiler verifies.

# 10.6 Allowed Assignments Between Superclass and Subclass Variables

Now that you’ve seen a complete application that processes diverse subclass objects poly- morphically, we summarize what you can and cannot do with superclass and subclass ob- jects and variables. Although a subclass object also is a superclass object, the two classes are nevertheless different. As discussed previously, subclass objects can be treated as objects of their superclass. But because the subclass can have additional subclass-only members, as- signing a superclass reference to a subclass variable is not allowed without an explicit cast— such an assignment would leave the subclass members undefined for the superclass object.

We’ve discussed three proper ways to assign superclass and subclass references to vari- ables of superclass and subclass types:

+   1. Assigning a superclass reference to a superclass variable is straightforward.
+   2. Assigning a subclass reference to a subclass variable is straightforward.
+   3. Assigning a subclass reference to a superclass variable is safe, because the subclass object is an object of its superclass. However, the superclass variable can be used to refer only to superclass members. If this code refers to subclass-only members through the superclass variable, the compiler reports errors.

# 10.7 final Methods and Classes

We saw in Sections 6.3 and 6.10 that variables can be declared final to indicate that they cannot be modified after they’re initialized—such variables represent constant values. You also declare method parameters final to prevent them from being modified in the meth- od’s body. It’s also possible to declare methods and classes with the final modifier.