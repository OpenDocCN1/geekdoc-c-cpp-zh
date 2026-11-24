```
```csharp
{
    throw new EncogError("Invalid command: "
        + this.line);
}
String key = arg.Substring(
    0, index2).ToLower().Trim();
String value = arg.Substring(index2 + 1).Trim();
this.args[key] = value;
}
ExecuteCommand(command, this.args);
}
```
```

```
```csharp
private String GetArg(String name)
{
    String result = this.args[name];
    if (result == null)
    {
        throw new EncogError("Missing argument "
            + name + " on line: "
            + this.line);
    }
    return result;
}
```
```

```
```csharp
private void ProcessCreateTraining()
{
    String strWidth = GetArg("width");
    String strHeight = GetArg("height");
    String strType = GetArg("type");

    this.downsampleHeight = int.Parse(strWidth);
    this.downsampleWidth = int.Parse(strHeight);

    if (strType.Equals("RGB"))
    {
        this.downsample = new RGBDownsample();
    }
    else
    {
        this.downsample =
            new SimpleIntensityDownsample();
    }

    this.training =
        new ImageNeuralDataSet(
```
```