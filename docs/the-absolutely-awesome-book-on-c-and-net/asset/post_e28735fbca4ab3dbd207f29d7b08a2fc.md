
When no code outside the current assembly can access a member (this is true for private, internal and private protected members), then all the code that's using it can be changed at the same time as the member itself. This makes the changes possible without having to think about backward compatibility at the level of that method. Taking this into consideration, it's best to always use the strictest accessibility level possible for every member.

There are two more language features affecting member accessibility:

- Using the assembly level attribute InternalsVisibleToAttribute, an assembly can specify that all its internal (and protected internal) members will be accessible from another assembly which is specified with this attribute at compile time (by name, or by name and public key token for signed assemblies). Using this attribute is usually considered a bad practice. In certain scenarios, it might make sense to give such access to an assembly containing tests, although it should also be possible (and often better) to test internal members through other methods calling them, which are accessible from outside their assembly.

```csharp
// can be placed in any file compiled into the assembly
[assembly: InternalsVisibleTo("TestAssembly")]
```

- Using reflection, members can be accessed and invoked without regard to their accessibility level. However, it is very dangerous to directly access members which are considered hidden, as they can change any time without warning (especially when the code is not under our control). On top of the negative performance implications, this is another reason to avoid reflection whenever possible.

## Q24. What are the advantages and disadvantages of abstract classes over interfaces?

Interfaces are the basis for polymorphism in C#. They specify a collection of members (methods, properties, events and indexers) with signatures only, i.e. without bodies.

```csharp
interface ISampleInterface
{
    int Method(int arg);
    int Property { get; set; }
    event EventHandler<EventArgs> MethodInvoked;
    string this[int index] { get; set; }
}
```

These members must be implemented by every class implementing that interface.

```csharp
class SampleClass : ISampleInterface
{
    public int Method(int arg)
    {
        OnMethodInvoked();
        return arg * 2;
    }

    public int Property { get; set; }

    public event EventHandler<EventArgs> MethodInvoked;

    private void OnMethodInvoked()
    {
        MethodInvoked?.Invoke(this, new EventArgs());
    }

    private Dictionary<int, string> indexerDictionary = new Dictionary<int, string>();

    public string this[int index]
    {
        get
        {
            return indexerDictionary[index];
        }
        set
        {
            indexerDictionary[index] = value;
        }
    }
}
```

However, interfaces don't contain any code that could be reused by different classes implementing the interface. Each implementing class must contain all the required code itself.

To avoid repeating the same code in similar classes implementing the interface, abstract classes can be used.

```csharp
abstract class SampleAbstractClass : ISampleInterface
{
    public abstract int MethodImplementation(int arg);

    public int Method(int arg)
    {
        OnMethodInvoked();
        return MethodImplementation(arg);
    }

    public virtual int Property { get; set; }

    public event EventHandler<EventArgs> MethodInvoked;

    protected virtual void OnMethodInvoked()
    {
        MethodInvoked?.Invoke(this, new EventArgs());
    }

    protected Dictionary<int, string> indexerDictionary = new Dictionary<int, string>();

    public virtual string this[int index]
    {
        get
        {
            return indexerDictionary[index];
        }
        set
        {
            indexerDictionary[index] = value;
        }
    }
}
```

Of course, any member marked as virtual can be overridden in a class deriving from this abstract class, thereby allowing the existing code to be reused, enhanced or replaced by different code.

The main distinguishing feature of abstract classes is, just like interfaces, they cannot be instantiated directly. This allows them to contain abstract methods which just like methods in interfaces, only specify the signature and don't have an implementation. Any deriving non-abstract class is required to provide an implementation for any abstract methods in its base abstract class. These derived non-abstract classes are the ones that are then instantiated.

Although abstract classes don't need to implement an interface, they most often do. Deriving from an abstract class instead of an interface directly is usually simpler and requires less code to be written because a lot of it is already included in the base abstract class.

```csharp
class SampleImplementingClass : SampleAbstractClass
{
    public override int MethodImplementation(int arg)
    {
        return arg * 2;
    }
}
```

At a quick glance, abstract classes seem to be a more flexible alternative to interfaces: they can still declare methods without implementations, but can also include virtual members with existing code which can be reused or replaced, as well as non-virtual members.

However, there's a very important limitation to abstract classes. Since C# doesn't support multiple inheritance, a class can only derive from a single base abstract class. There's no such limitation for interfaces – classes can implement any number of different interfaces.

## Q25. When should one explicitly implement an interface member?

Usually interface members are implemented in a class as if they were regular class members. This is called *implicitly implementing* an interface member.

```csharp
public interface ISimpleInterface
{
    void Method();
}
```

```csharp
public class ImplicitImplementation : ISimpleInterface
{
    public void Method()
    {
        Console.WriteLine("Implicit implementation");
    }
}
```

Such a member is accessible on a class directly, just like any other member of the class.

```csharp
var instance = new ImplicitImplementation();
instance.Method(); // outputs: Implicit implementation
```

It can still be accessed after casting the class to the interface.

```csharp
var instance = new ImplicitImplementation();
var asInterface = (ISimpleInterface)instance;
asInterface.Method(); // outputs: Implicit implementation
```

That's not the only way to implement an interface member. Alternatively, it can be implemented explicitly. The syntax in this case is a bit different.

```csharp
public class ExplicitImplementation : ISimpleInterface
{
    void ISimpleInterface.Method()
    {
        Console.WriteLine("Explicit implementation");
    }
}
```

The behavior of explicitly implemented interface members is also different. They aren't treated as regular class members and therefore aren't accessible directly.

```csharp
var instance = new ExplicitImplementation();
instance.Method(); // will not build
```

The only way to access an explicitly implemented interface member is to cast an instance of the class it is implemented in, to the interface it belongs to.

```csharp
var instance = new ExplicitImplementation();
var asInterface = (ISimpleInterface)instance;
asInterface.Method(); // outputs: Explicit implementation
```

This allows members to be hidden when they aren't relevant to the implementing class and only make sense to be called as part of the interface. It also allows a class to have two different methods with the same name: one accessible as a class member, and the other one accessible as an interface member.

```csharp
public class ClassMemberAndExplicitImplementation : ISimpleInterface
{
    public void Method()
    {
        Console.WriteLine("Regular class member");
    }

    void ISimpleInterface.Method()
    {
        Console.WriteLine("Explicit implementation");
    }
}
```

```csharp
var instance = new ClassMemberAndExplicitImplementation();
instance.Method(); // outputs: Regular class member

var asInterface = (ISimpleInterface)instance;
asInterface.Method(); // outputs: Explicit implementation
```

The possibilities of explicitly implemented members doesn't stop here. A class can implement multiple interfaces containing a member with the same signature. If the members were implemented implicitly, then a single method could be used for implementing all of them.

```csharp
public interface ISecondInterface
{
    void Method();
}
```

```csharp
public class ImplicitTwoInterfaces : ISimpleInterface, ISecondInterface
{
    public void Method()
    {
        Console.WriteLine("Implicit implementation");
    }
}
```
