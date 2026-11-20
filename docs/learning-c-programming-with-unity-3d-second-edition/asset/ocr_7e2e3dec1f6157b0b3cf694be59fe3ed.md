```
```csharp
void FirstInterface.SameFunction()
{
    Debug.Log("First SameFunction Called.");
}
void SecondInterface.SameFunction()
{
    Debug.Log("Second SameFunction Called.");
}
```
```

The explicit declaration is used by the interface name followed by the dot operator and the function name in the function declaration. To follow this up, each interface function needs to be called.

```
```csharp
public virtual void SameFunction()
{
    Debug.Log("Which version is Called?");
    ((FirstInterface)this).SameFunction();
    ((SecondInterface)this).SameFunction();
}
```
```

The non-explicit implementation needs to call the explicit forms of the function call by casting to the interface within the class implementing them. The reference to the class itself is done with the this keyword. A cast from the class itself is done to the specific interface using the (FirstInterface) or (SecondInterface) syntax. This provides the connection to the specific interface in the class implementing that interface. The dot operator is used to call the function from the specific interface after the cast.

```
```
((SecondInterface)this).SameFunction();
/*
    *
    *
    *
    *   reference
    *   to this class
    *   which implements
    *   the interfaces
    *
    *
    *   the interface to      the function in
    *   cast into from        the interface
    *   this class            to call
    *
*/
```
```

When the implementing class marks the SameFunction() as virtual, any implementing class will then call all three versions of the function.

```
```csharp
class ImplementsBoth : ImplementsFirstAndSecond
{
    public override void SameFunction()
    {
        base.SameFunction();
    }
}
```
```