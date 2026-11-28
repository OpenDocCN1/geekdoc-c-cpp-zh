```
public class ClassMemberAndExplicitImplementation :
ISimpleInterface
{
public void Method()
{
Console.WriteLine("Regular class member");
}
}

void ISimpleInterface.Method()
{
Console.WriteLine("Explicit implementation");
}
}
```

```
var instance = new ClassMemberAndExplicitImplementation();
instance.Method(); // outputs: Regular class member

var asInterface = (ISimpleInterface)instance;
asInterface.Method(); // outputs: Explicit implementation
```

The possibilities of explicitly implemented members doesn't stop here. A class can implement multiple interfaces containing a member with the same signature. If the members were implemented implicitly, then a single method could be used for implementing all of them.

```
public interface ISecondInterface
{
void Method();
}
```

```
public class ImplicitTwoInterfaces : ISimpleInterface,
ISecondInterface
{
public void Method()
{
Console.WriteLine("Implicit implementation");
}
}
```