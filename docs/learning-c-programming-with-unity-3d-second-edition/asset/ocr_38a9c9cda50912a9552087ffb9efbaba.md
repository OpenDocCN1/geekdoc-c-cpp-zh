![](bbox=[0.103, 0.102, 0.878, 0.342])

This can automatically be stubbed out by using the helper icon in VisualStudio. Selecting Implement interface will generate the following code:

```
```csharp
class ImplementsThis : IThis
{
    public string ThisName
    {
        get => throw new System.NotImplementedException();
        set => throw new System.NotImplementedException();
    }

    public void ThisFunction()
    {
        throw new System.NotImplementedException();
    }
}
```
```

This shouldn't be the final code, but it's telling us what we need to provide to complete the implementation.

```
```csharp
class ImplementsThis : IThis
{
    private string thisName;
    public string ThisName
    {
        get
        {
            return thisName;
        }
        set
        {
            thisName = value;
        }
    }

    public void ThisFunction()
    {
        Debug.Log("Hello, my name is " + thisName);
    }
}
```
```