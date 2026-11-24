# Instantiating an Object by Using Properties

```
Employee john = new Employee { Name = "John" };
Employee louisa = new Employee() { Department = "Technical" };
Employee mike = new Employee
{
    Name = "Mike"
    Department = "Technical"
};
```

+   - An object initializer avoids problems with defining several constructors
+   - A default constructor should instantiate properties to default values
+   - A constructor is called the object initializer
+   - A constructor is always run first, and properties are set after, so properties take precedence
+   - An object initializer can use no brackets to call the default constructor, brackets with no parameters to explicitly call the default constructor, or brackets with parameters to call a nondefault constructor

# Key Points

You have previously seen how to use a constructor to instantiate an object and initialize its fields. You can declare several constructors, with different signatures, to enable other developers to set various combinations of fields in your type to appropriate values; however, this approach is problematic if you have more than a small number of fields or several properties of the same type.

The following code example shows a simple class with several constructors.

```
class Employee
{
    private string name;
    private string department;

    // Initialize both fields
    public Employee(string empName, string empDepartment)
    {
        this.name = Name;
        this.department = Department;
    }
}
```