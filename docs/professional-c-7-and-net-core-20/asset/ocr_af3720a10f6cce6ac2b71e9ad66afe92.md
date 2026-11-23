MethodInfo object, which contains details about a method. GetMethods returns an array of such references. As the names suggest, the difference is that GetMethods returns details about all the methods, whereas GetMethod returns details about just one method with a specified parameter list. Both methods have overloads that take an extra parameter, a BindingFlags enumerated value that indicates which members should be returned—for example, whether to return public members, instance members, static members, and so on.

For example, the simplest overload of GetMethods takes no parameters and returns details about all the public methods of the data type:

```
Type t = typeof(double);
foreach (MethodInfo nextMethod in t.GetMethods())
{
    // ...
}
```

The member methods of Type that follow the same pattern are shown in the following table. Note that plural names return an array.

| TYPE OF OBJECT RETURNED | METHOD(S) |
| :--- | :--- |
| ConstructorInfo | GetConstructor, GetConstructors |
| EventInfo | GetEvent, GetEvents |
| FieldInfo | GetField, GetFields |
| MemberInfo | GetMember, GetMembers, GetDefaultMembers |
| MethodInfo | GetMethod, GetMethods |
| PropertyInfo | GetProperty, GetProperties |

The GetMember and GetMembers methods return details about any or all members of the data type, regardless of whether these members are constructors, properties, methods, and so on.

# The TypeView Example

This section demonstrates some of the features of the Type class with a short example, TypeView, which you can use to list the members of a data type. The example demonstrates how to use TypeView for a double; however, you can swap this type with any other data type just by changing one line of code in the example.

The result of running the application is this output to the console:

```
Analysis of type Double
Type Name: Double
Full Name: System.Double
Namespace: System
Base Type: ValueType
public members:
System.Double Method IsInfinity
System.Double Method IsNegativeInfinity
System.Double Method IsNaN
System.Double Method CompareTo
System.Double Method Equals
System.Double Method op_Equality
System.Double Method op_Inequality
System.Double Method op_LessThan
```