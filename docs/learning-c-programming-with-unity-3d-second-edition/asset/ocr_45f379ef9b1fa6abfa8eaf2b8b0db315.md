```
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
```

Another example for Attributes is to hold a value for a class value. Attributes can only hold onto values that inherit directly from object. This means that most of Unity's specific data types like Vector3 and GameObject cannot be stored in an attribute. Attribute constructors are limited to storing simple type literals or POD types.

# class Character

```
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
```

The field tagged by the attribute shows the constructor creating the attribute. The syntax reveals the values the attribute will store when it's created.

```
```csharp
Character character = new Character();
```
```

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
```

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
```