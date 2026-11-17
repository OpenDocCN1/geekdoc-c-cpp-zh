```
MethodInfo method = type.GetMethod("Process");
method.Invoke(obj, null);
}
```

```
// More efficient code without reflection
```

```
public interface IDataProcessor
{
    void Process();
}
```

```
public void ProcessData(IDataProcessor processor)
{
    processor.Process();
}
```

```
...
```