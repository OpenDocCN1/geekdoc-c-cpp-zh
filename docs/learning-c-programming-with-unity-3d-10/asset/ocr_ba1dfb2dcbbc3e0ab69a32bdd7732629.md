```
{
    Counter++;
    Debug.Log(Counter);
}
```

With the inheritance changed here, we get a simple warning:

```
Assets/Abstraction.cs(18,22): error CS0534: 'Abstraction.ChildClass' does not implement inherited abstract member 'Abstraction.SecondaryClass.AtLimit()'
Assets/Abstraction.cs(19,22): error CS0534: 'Abstraction.ChildClass' does not implement inherited abstract member 'Abstraction.SecondaryClass.SetLimit(int)'
```

We need to implement the abstract member AtLimit(); and SetLimit(int); which is great; this means that we get to keep our current implementation of ImportantFunction() and we need to add only the missing functions.

```
sealed class ChildClass : SecondaryClass
{
    public override void ImportantFunction()
    {
        Counter++;
        Debug.Log(Counter);
    }
    public override bool AtLimit()
    {
        return Counter >= Limit;
    }
    public override void SetLimit(int l)
    {
        Limit = l;
    }
}
```

Here we've written some simple implementations of AtLimit(); and SetLimit(int); for the ChildClass. To check if we are indeed at the limit, we use return Counter >= Limit;. This works only because Limit is a member of the SecondaryClass and Counter is found in BaseClass. The inheritance allows the ChildClass to use both of these data fields together.

Next we have SetLimit(int); that accepts a number to set the limit. In the Start () function in the Abstraction.cs class, we can add the following code to test our modifications to ChildClass:

```
ChildClass c = new ChildClass();
c.SetLimit(2);
c.ImportantFunction(); //prints 1
Debug.Log(c.AtLimit()); //prints False
c.ImportantFunction(); //prints 2
Debug.Log(c.AtLimit()); //prints True
```

This sends the following output to the Console panel in Unity 3D:

```
1
UnityEngine.Debug:Log(Object)
ChildClass:ImportantFunction() (at Assets/Abstraction.cs:23)
Abstraction:Start () (at Assets/Abstraction.cs:52)
False
UnityEngine.Debug:Log(Object)
Abstraction:Start () (at Assets/Abstraction.cs:53)
```