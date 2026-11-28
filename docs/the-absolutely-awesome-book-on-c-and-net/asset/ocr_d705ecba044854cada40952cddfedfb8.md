```
```csharp
OnMethodInvoked();
return arg * 2;
}
```
```

```
```csharp
public int Property { get; set; }
```
```

```
```csharp
public event EventHandler<EventArgs> MethodInvoked;
```
```

```
```csharp
private void OnMethodInvoked()
{
    MethodInvoked?.Invoke(this, new EventArgs());
}
```
```

```
```csharp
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
```
```

However, interfaces don't contain any code that could be reused by different classes implementing the interface. Each implementing class must contain all the required code itself.

To avoid repeating the same code in similar classes implementing the interface, abstract classes can be used.

```
```csharp
abstract class SampleAbstractClass : ISampleInterface
{
    public abstract int MethodImplementation(int arg);
    public int Method(int arg)
```
```