
In the fragment we create a new set of data to save. In here we create a number of characters. The ParameterData settings in the Inspector panel in the editor will make modifications to the data being saved.

| Players | 5 |
| Min Range | 3 |
| Max Range | 10 |

The data here turns into settings to be saved in the data.

```
{
"Characters": [
{
"Name": "FaFa",
"HitPoints": 9,
"Defense": 5,
"Offense": 9
},
{
"Name": "MaFa",
"HitPoints": 8,
"Defense": 9,
"Offense": 8
},
{
"Name": "LaLa",
"HitPoints": 4,
"Defense": 8,
"Offense": 3
},
{
"Name": "MaMa",
"HitPoints": 8,
"Defense": 3,
"Offense": 3
},
{
"Name": "LaDa",
"HitPoints": 7,
"Defense": 9,
"Offense": 7
}
],
"Town": "Someville",
"players": 5
}
```

Characters are saved and written to a Data.json file in the Chapter 8 Unity Project directory. When the file is first opened it’ll be a long unbroken stream of text. In Visual Studio you can reformat the Json file into what is seen above. If the [Serializable] tag is left out, then the array of characters gets omitted from being written to the data file being saved.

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

## 8.10.2 Custom Attributes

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

## 8.10.3 Custom Attributes for Default Values

Setting default values for fields in Unity is usually something set up in a Prefab or setting values in the Inspector. The values become difficult to retrieve in runtime.

```csharp
[AttributeUsage(AttributeTargets.Field)]
class DefaultValue : Attribute
{
    public object Value;
    public string Name;
    public DefaultValue(string name, object value)
    {
        Name = name;
        Value = value;
    }
}
```

Another example for Attributes is to hold a value for a class value. Attributes can only hold onto values that inherit directly from object. This means that most of Unity's specific data types like Vector3 and GameObject cannot be stored in an attribute. Attribute constructors are limited to storing simple type literals or POD types.

### class Character

```csharp
class Character
{
    [DefaultValue("Health", 10)]
    public int HP;
    [DefaultValue("Magic", 10)]
    public int MP;
    // excluded from default settings
    public int XP;
    public float Time;
}
```

```csharp
Character character = new Character();
```

```csharp
var fields = typeof(Character).GetFields();
foreach (var f in fields)
{
    DefaultValue d = f.GetCustomAttribute(typeof(DefaultValue)) as DefaultValue;
    if (d != null)
    {
        f.SetValue(character, d.Value);
    }
}
```

```csharp
Debug.Log("character.HP " + character.HP);
// character.HP 10
Debug.Log("character.MP " + character.MP);
// character.MP 10
Debug.Log("character.XP " + character.XP);
// character.XP 0
Debug.Log("character.Time " + character.Time);
// character.Time 0
```

The GetFields() function is provided by System.Reflection. The character type reveals a list of the available fields in the class. A simple search through each field allows us to check and set values if the tag exists.

As a human reading a function like int AddInts(int a, int b), you're able to understand that it's a function with two arguments and an int return type. Reflection gives us the ability to read the function's arguments, return type, and its name. However, this might not be enough information to work with.

Reflection allows your code to make decisions based on attributes assigned to struct or class members. Once your code can read these attributes, you're able to apply logic and make decisions on which function to use. If we were able to assign additional information to a function or field, we would be able to better scheme up new ways to make our code smarter.

Attributes need to be prepared before they are used. A custom attribute is a class that inherits from the System.Attribute class. The class itself is also labeled as a special class that is used to define custom attributes.

## 8.10.4 Multiple Attributes

Each custom attribute should be specific. The special instructions or hint which you mark a field or function with should be for a specific use. If you need to add multiple attributes to a class member, then you can stack them.

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
```

The addition of AllowMultiple = true tells the attribute that you can stack different attributes over a class member. In addition, we can add the Inherited = true option to this attribute as well. This class tells anything inspecting this attribute that any child class inheriting the member will also have the accompanying attribute.

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
class SpecialAttribute : Attribute
{
}
```

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = false)]
class SuperficialAttribute : Attribute
{
}
```

```
[Special, Superficial]
class BaseThing
{
    SuperficialAttribute.SuperficialAttribute()
}
```

```
class SuperThing : BaseThing
{
}
```

In use, the above BaseThing class has both Special and SuperficialAttributes tagged. The superficial attribute has Inherited = false. This means that SuperThing, which inherits from BaseThing, will not have the superficial attribute.

```
Debug.Log("BaseThing's Attributes:");
var attribs = typeof(BaseThing).GetCustomAttributes(true);
foreach (var attrib in attribs)
{
    Debug.Log(attrib);
}
```

```
// BaseThing's Attributes:
// Attributes+SpecialAttribute
// Attributes+SuperficialAttribute
```

Logging the custom attributes on the BaseThing reveals both the Special and SuperficialAttributes. The SuperThing only has the special attribute.

```
Debug.Log("SuperThing's Attributes:");
var attribs = typeof(SuperThing).GetCustomAttributes(true);
foreach (var attrib in attribs)
{
    Debug.Log(attrib);
}
```

```
// SuperThing's Attributes:
// Attributes+SpecialAttribute
```

The attributes are also applied to the BaseThing as [Special, Superficial] where the Attribute part of the name has been omitted. A simple feature of the Attribute class has allowed trimming the end of the name of the attribute. You're still allowed to use SpecialAttribute, but C# has allowed the obvious part of the name to be used alone.

To make things simple, we can check the types of attributes and cast them as they are found. Once they have been cast, we can extract the expected information and make use of it. In this example, we're just looking at simple casts to find the attributes. Once the attribute is found, we have both the information from the attribute and the member of the class the attribute is associated with.

## 8.10.5 Putting Attributes to Work

To make an attribute useful, we can make special classes that don't rely on an active Update() function. The MonoBehaviour base class makes them considerably more controllable. To make these classes controllable we use a MonoBehaviour class to inspect and start co-routines for more simple classes.

```
[AttributeUsage(AttributeTargets.Method |
AttributeTargets.Event |
AttributeTargets.Delegate,
AllowMultiple = true,
Inherited = true)]
class UpdateAttribute : Attribute
{
    public float Delay;
    public UpdateAttribute(float delay)
    {
        Delay = delay;
    }
}
