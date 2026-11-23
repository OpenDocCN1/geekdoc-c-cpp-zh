This example uses the Vector class:

```
Type::Vector = typeof(Vector);
Console.WriteLine(vectType.IsAbstract); // writes false
Console.WriteLine(vectType.IsClass); // writes true
Console.WriteLine(vectType.IsEnum); // writes false
Console.WriteLine(vectType.IsPrimitive); // writes false
Console.WriteLine(vectType.IsValueType); // writes false
```

Finally, you can also retrieve a reference to the assembly in which the type is defined. This is returned as a reference to an instance of the System.Reflection.Assembly class, which is examined shortly:

```
Type t = typeof(Vector);
Assembly containingAssembly = new Assembly(t);
```

# Methods

Most of the methods of System.Type are used to obtain details about the members of the corresponding data type—the constructors, properties, methods, events, and so on. Quite a large number of methods exist, but they all follow the same pattern. For example, two methods retrieve details about the methods of the data type: GetMethod and GetMethods. GetMethod() returns a reference to a System.Reflection .MethodInfo object, which contains details about a method. GetMethods returns an array of such references. As the names suggest, the difference is that GetMethods returns details about all the methods, whereas GetMethod returns details about just one method with a specified parameter list. Both methods have overloads that take an extra parameter, a BindingFlags enumerated value that indicates which members should be retrieved—for example, whether to return public members, instance members, static members, and so on.

For example, the simplest overload of GetMethods takes no parameters and returns details about all the public methods of the data type:

```
Type t = typeof(double);
MethodInfo[] methods = t.GetMethods();
foreach [MethodInfo nextMethod in methods)
{
// etc.
}
```

The member methods of Type that follow the same pattern are shown in the following table. Note that plural names return an array.

| TYPE OF OBJECT RETURNED | METHOD(S) |
| :--- | :--- |
| ConstructorInfo | GetConstructor(), GetConstructors() |
| EventInfo | GetEvent(), GetEvents() |
| FieldInfo | GetField(), GetFields() |
| MemberInfo | GetMember(), GetMembers(), GetDefaultMembers() |
| MethodInfo | GetMethod(), GetMethods() |
| PropertyInfo | GetProperty(), GetProperties() |

The GetMember and GetMembers methods return details about any or all members of the data type, regardless of whether these members are constructors, properties, methods, and so on.