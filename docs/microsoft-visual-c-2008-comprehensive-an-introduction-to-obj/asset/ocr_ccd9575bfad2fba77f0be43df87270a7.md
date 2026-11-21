```
```
class Employee
{
    public int IdNumber {get; set;}
}
```
```

Figure 7-37 A simple Employee class

Of course, you also can create separate Employee objects with unique names, such as in the following statement:

```
```
Employee painter, electrician, plumber;
```
```

For many programs, however, it is far more convenient to create an array of Employee objects. An array named empArray that holds seven Employee objects is defined by the following:

```
```
Employee[] empArray = new Employee[7];
```
```

This statement reserves enough computer memory for the references to seven Employee objects named empArray[0] through empArray[6]. It does not actually construct those Employees; instead, you must call the seven individual constructors to do so. Because the Employee class in Figure 7-37 contains a default constructor that requires no arguments, the following loop calls the constructor seven times:

```
```
for(int x = 0; x < empArray.Length; ++x)
    empArray[x] = new Employee();
```
```

As x varies from 0 through 6, each of the seven empArray objects is constructed.

> > When you create an array from a value type, such as int or char, the array holds the actual values. When you create an array from a reference type, such as a class you create, then the array holds the memory addresses of the objects. In other words, the array “refers to” the objects instead of containing the objects.

> > You can create an array of objects and provide default values to the elements’ constructors in one step. For example, if an Inventory class contains a constructor that requires an integer argument, you can declare an array of Inventory objects by writing the following:
> ```
> Inventory[] Items = { new Inventory(123), new
> Inventory(345), new Inventory(6789));
> ```

To use a method that belongs to an object that is part of an array, you insert the appropriate subscript notation after the array name and before the dot-method. For example, to set all seven Employee IdNumber properties to 999, you can write the following:

```
```
for(int x = 0; x < empArray.Length; ++x)
    empArray[x].IdNumber = 999;
```
```