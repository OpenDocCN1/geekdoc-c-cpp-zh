
```
public void Repair()
{
}
}
```

Other code for handling the weapon does not need to know anything about these details. It is only interested in the common interface of all weapons. The Player class could hold a reference to the weapon in use and have a method for attacking an enemy with that weapon:

```
class Player
{
    public IWeapon Weapon { get; set; }
    public void Attack(IEnemy enemy)
    {
        Weapon?.Attack(enemy);
    }
}
```

The code would work correctly, no matter which weapon the player had. If the player used a sword, the Sword.Attack method would be invoked. If a bow is used, the Bow.Attack method would be invoked.

This behavior is not limited only to classes that directly implement the interface. We can imagine a different sword which would mostly behave like our existing sword with only a minor difference.

For example, a poisoned sword would poison the enemy in addition to inflicting direct damage on him. Instead of fully implementing the IWeapon interface again, we could derive the PoisonedSword class from our existing Sword class to avoid repeating the same code in both of them.

For this to work, we first need to mark the Attack method in our original Sword class as virtual so that the compiler will allow overriding it:

```
public virtual void Attack(IEnemy enemy)
{
    if (Durability > 0)
    {
        enemy.Health -= Damage;
        Durability--;
    }
}
```

In the derived class, we only need to implement the Attack method which is the only one that behaves differently from the base Sword class:

```
class PoisonedSword : Sword
{
    public override void Attack(IEnemy enemy)
    {
        if (Durability > 0)
        {
            enemy.Poisoned = true;
        }
        base.Attack(enemy);
    }
}
```

The code from the base class will still be executed because we are calling base.Attack. If we didn't do that, we could have a completely different implementation for the Attack method while still keeping everything else in the base class unchanged.

No matter how we try to call the Attack method on an instance of PoisonedSword, the same code from PoisonedSword.Attack will get called:

```
PoisonedSword poisonedSword = new PoisonedSword();
poisonedSword.Attack(enemy); // will execute PoisonedSword.Attack

Sword sword = poisonedSword;
sword.Attack(enemy); // will still execute PoisonedSword.Attack

IWeapon weapon = poisonedSword;
weapon.Attack(enemy); // will still execute PoisonedSword.Attack
```

Because of polymorphism, the compile time type of a variable is not important. The code to be executed will always be determined based on its run time type.

## Q23. What is the meaning of individual accessibility levels?

Each member of a namespace or a type will always be visible to other members within the same scope. Accessibility levels are used to specify who else can see (and access) these members outside their own scope.

Namespaces can only contain types (classes, structs, interfaces, enums and delegates). Only two different accessibility levels are supported for members inside namespaces:

**Internal** members are only visible within their own assembly, i.e. their own compilation unit: library (dll) or executable (exe).

**Public** members don't have this restriction: they are also visible from other assemblies which must of course reference their assembly to access them.

```
namespace SampleTypes
{
    public class ExternallyVisibleType
    {
        // visible in other assemblies
    }

    internal class HiddenType
    {
        // visible only in its own assembly
    }
}
```

When no access modifier is specified for a member, its accessibility level will default to internal. However, it's a good idea to always clearly specify the intended behavior by explicitly using the desired access modifier.

Members placed inside classes support several additional accessibility levels in comparison to those placed directly inside namespaces.

Most class members (e.g. methods, properties, fields, events, etc.) cannot be placed outside classes, structs or interfaces. However, other types can be nested inside classes. The following basic accessibility levels are supported for all members:

- **Private** members are only visible to other members within the same class.

- **Protected** members expand their visibility to members in classes which derive from their own class.

- **Internal** members are only visible inside their own assembly. This is true even if their parent class is declared as `public`: the class will then be visible in other assemblies, but the internal member won't.

- **Public** members have no visibility restrictions. However, they can only be accessed where their parent class is visible as well.

```
public class SampleType
{
    private void ClassSpecificMethod()
    {
        // visible only inside the SampleType class
    }

    protected void MethodForDerivedClasses()
    {
        // visible inside the SampleType class and any class deriving from it
    }

    internal void AssemblySpecificMethod()
    {
        // visible in its own assembly only
    }

    public void FullyVisibleMethod()
    {
        // visible everywhere
    }
}
```

There are two additional accessibility levels. Each one of them is specified using two access modifiers:

- **Protected internal** members are visible inside every class deriving from their class just like protected members. But they are also visible throughout their own assembly, even in classes which don't derive from their class.

- **Private protected** members are much more restricted. They are only visible inside classes which derive from their own class. But not all of them. These classes must also be defined in the same assembly. Private protected members won't be accessible inside classes in other assemblies, which are also deriving from this class. This accessibility level was introduced in C# 7.2 and is not supported in earlier versions of the language.

In a way, 'protected internal' and 'private protected' accessibility levels are similar. They both modify the behavior of the protected accessibility level:

- Protected internal expands the visibility to all types within the same assembly in addition to all derived types.

- Private protected restricts the visibility to only those derived types which are defined within the same assembly.

When no access modifier is set for a member in a class, its visibility will be set to private by default. As for members inside namespaces, it's a good practice to always specify the desired accessibility level explicitly and make the intention clear to anyone reading the code.

Other types are not as flexible as classes. As a result, they don't support some accessibility levels because these wouldn't make sense:

- Structs cannot be derived from. Therefore, the accessibility levels which define different visibility for derived types are not supported. Hence, the only access modifiers supported are private, internal and public.

- Interfaces and enums can only contain public members. Hence, they don't allow using any access modifier, not even public, as all members are public by default anyway.

```
public interface SampleInterface
{
    // all members are public
    void PublicMember();
    void AnotherPublicMember();
}
```

```
public enum SampleEnum
{
    // all members are public
    PublicValue,
    AnotherPublicValue
}
```

- Delegates don't contain any other members to apply access modifiers to.

Setting the correct accessibility level for each member of a type or namespace is important because this allows hiding internal implementation details from other code using the member's parent (either type or namespace).

If some code can't access a member, it won't be able to use it directly and take a dependency on it. The less accessible a member is, the less code will be dependent on it and the easier it will be to change, no matter whether the change affects just the behavior, or also the member signature. The member could even be deleted altogether.
