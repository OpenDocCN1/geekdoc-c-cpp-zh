collection of `Employee` objects (some of type `Manager` and some of type `Employee`). If you iterate over the list using the base class (for each employee), you get a different method called on the `Manager` class depending on whether you hid the member (in which case, the base class method is called) or override the member (in which case, the derived class method is called).

# Overloading Members

You can also create multiple versions of the same procedure. All versions of a procedure can be defined inside the same class, or you can have a few versions in a base class and yet other versions in a derived class. This is useful when you need to preserve the name of the procedure but need to create different versions that each take different parameters. Creating multiple versions of a procedure is called overloading or hiding by signature (as in the method's calling signature).

Overloading a method must follow rules designed to make each overload somehow different from all the others. Of course, each overload has the same name. However, you must change either the number of parameters the method accepts, the data type of one or more of those parameters, or the order of the parameters. You create a valid overload by changing one or more of these items to make the overload signature unique. Note that changing the return type, if the method returns a value, is not sufficient to create an overload; nor is changing just a parameter modifier.

For example, suppose you were creating a method to return the number of vacation days left for an employee. You might allow the users of this method to get the vacation days left for the current year, a supplied month, or a supplied month and year. In this case, the users of your method see a single method with multiple overloads. You implement this overloading similar to the following code.

# C#

Click here to view code image

```
public short GetVacationUsed()
{
    //returns all vacation used in the current year
}

public short GetVacationUsed(short monthNumber)
{
    //returns all vacation used in the given month of
the current year
}

public short GetVacationUsed(short monthNumber, short
year)
{
    //returns all vacation used in the given month and
year
}
```

# VB