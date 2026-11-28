properties at runtime just like the ExpandoObject does:

```
dynamic person = new MyDynamicObject();
person.Name = "John";
person.Surname = "Doe";
person.Age = 42;

Console.WriteLine($"{{person.Name}} {{person.Surname}}, {{person.Age}}");
```

We can even add methods to it using the same approach: by assigning lambdas as delegates to its members:

```
person.AsString = (Func<string>)(() => $"{person.Name} {person.Surname}, {person.Age}");
Console.WriteLine(person.AsString());
```

We didn't use the standard method name ToString this time because it wouldn't work as expected. If we did, DynamicObject's default ToString method would still be called. Unlike ExpandoObject, DynamicObject first tries to bind all member accesses to its own members and only if that fails, it delegates the resolution to its TryGetMember method. Since DynamicObject has its ToString method just like any other object in the .NET framework, the call will be bound to it and TryGetMember won't be called at all.

Thanks to this behavior, we can implement methods directly in our derived class and they will be invoked as expected:

```
public bool RemoveMember(string name)
{
    return members.Remove(name);
}
```

If we need a more dynamic behavior, we can still override the TryInvokeMember method. In the following example we will expose all methods of our internal dictionary without having to write specific code for each method. This gives the caller access to it similar to what ExpandoObject does.

```
public override bool TryInvokeMember(InvokeMemberBinder binder,
    object[] args, out object result)
{
```