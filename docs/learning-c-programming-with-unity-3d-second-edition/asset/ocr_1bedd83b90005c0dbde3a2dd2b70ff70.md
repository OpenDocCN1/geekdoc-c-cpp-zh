```
// to read the file back again
GameData ReadData(string dataPath)
{
    string dataText = File.ReadAllText(path);
    return JsonUtility.FromJson<GameData>(dataText);
}
```

```
data = ReadData(path);
```

To read the data that was written to the Data.json file we simply use the JsonUtility.FromJson() once the text from the data is read back. The combination of [Serializable] and writing data to Json is a useful combination. With this it's possible to save game data between sessions.

# 8.10.2 Custom Attributes

A custom attribute allows us to prepare information we'd like to apply to an object. The setup appears quite simple, but allows us to create a tag of our own creation.

```
[AttributeUsage(AttributeTargets.All)]
class CustomAttribute : Attribute
{
    public string customString = "A Custom Attribute";
}
```

```
[ClassSomething]
class Something
{
}
```

Once created and assigned over an object we can look for the specific attribute with Reflection.

```
// using Reflection, get the custom attributes of the
// Something class.
var memberInfos = typeof(Something).GetCustomAttributes(true);
foreach (var i in memberInfos)
{
    CustomAttribute custom = i as CustomAttribute;
    Debug.Log(custom.customString);
}
// A Custom Attribute
```

The GetCustomAttributes() function returns any tag given to the class type. We can create categories of objects we'd like to process for any number of classes. This gives us a system to highlight some objects as special. What makes the attribute usable on the class or any other specific type is that the attribute tag is applied to the custom attribute. In this case, the AttributeTargets.All is provided.

# 8.10.3 Custom Attributes for Default Values

Setting default values for fields in Unity is usually something set up in a Prefab or setting values in the Inspector. The values become difficult to retrieve in runtime.