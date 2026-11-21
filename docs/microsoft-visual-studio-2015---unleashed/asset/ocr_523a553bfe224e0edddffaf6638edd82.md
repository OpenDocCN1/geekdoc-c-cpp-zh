```
//trigger event, old model
{
    var onSave = OnSave;
    if (onSave != null)
    {
        onSave(this, args);
    }
}
```

```
//trigger event using null-conditional operator
{
    OnSave?.Invoke(this, args);
}
```