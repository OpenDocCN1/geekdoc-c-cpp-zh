Methods often return values to the code that called the method. To define a method that returns a value, you must indicate the method's return type (the class type of the returned data). In Visual Basic, you also use the keyword Function (instead of Sub). You use the Return keyword to indicate the value to return from your code. For example, if you were to add a method to calculate an employee's remaining sick day, you would do so as follows.

# C#

![](bbox=[0.11, 0.2, 0.4, 0.22])

```
public int GetRemainingSickDays()
{
   int _sickDays = 0;
   //calculate remaining sick days
   return _sickDays;
}
```

# VB

![](bbox=[0.11, 0.38, 0.4, 0.4])

```
Function GetRemainingSickDays() As Integer
   Dim _sickDays As Integer = 0
   'code to calculate remaining sick days
   Return _sickDays
End Function
```

In this example, note the return type defined in the method signature (first line of the method). Also note the use of the keyword Return to return a value from the method. In this case, that value is stored inside a variable defined as internal to the method.

# Member Accessibility

The properties, fields, and methods in your application are referred to as class members. Each member in your class is defined to have a specific access level. As you've seen, if you want other classes to be able to access a member, you must declare that member as public. If you want to reserve the member for accessibility only within the class, you declare it as private. These are two of the member accessibility levels available to you. The full complement of accessibility levels is described in Table 3.1.