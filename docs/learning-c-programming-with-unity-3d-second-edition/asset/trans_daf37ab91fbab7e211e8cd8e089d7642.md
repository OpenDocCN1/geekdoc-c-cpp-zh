

在片段中，我们创建一组新数据以供保存。在这里，我们创建了一些角色。编辑器 Inspector 面板中的 ParameterData 设置将对正在保存的数据进行修改。

| 玩家 | 5 |
| 最小范围 | 3 |
| 最大范围 | 10 |

这里的数据将转化为要保存在数据中的设置。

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

角色将被保存并写入第 8 章 Unity 项目目录中的 Data.json 文件。首次打开文件时，它将是一长串未中断的文本流。在 Visual Studio 中，您可以将 Json 文件重新格式化为上面所示的内容。如果省略了 [Serializable] 标记，则角色数组将被省略，不会写入正在保存的数据文件。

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

要读取写入 Data.json 文件的数据，只需在读取回数据文本后使用 JsonUtility.FromJson()。[Serializable] 与将数据写入 Json 的组合是一种有用的组合。通过此方法，可以在会话之间保存游戏数据。

## 8.10.2 自定义特性

自定义特性允许我们准备想要应用到对象上的信息。设置看起来非常简单，但允许我们创建自己的标签。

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

创建并分配给对象后，我们可以使用反射查找特定特性。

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

GetCustomAttributes() 函数返回应用于类类型的任何标签。我们可以为想要处理的任意数量的类创建对象类别。这为我们提供了一种将某些对象标记为特殊的系统。使特性可用于类或任何其他特定类型的是，特性标签被应用到自定义特性上。在此示例中，提供了 AttributeTargets.All。

## 8.10.3 用于默认值的自定义特性

在 Unity 中为字段设置默认值通常是在预制体中设置，或在 Inspector 中设置值。这些值在运行时难以检索。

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

特性的另一个示例是为类值保存一个值。特性只能保存直接继承自 object 的值。这意味着 Unity 的大多数特定数据类型（如 Vector3 和 GameObject）无法存储在特性中。特性构造函数仅限于存储简单类型字面量或 POD 类型。

### Character 类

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

GetFields() 函数由 System.Reflection 提供。Character 类型揭示了类中可用字段的列表。通过简单搜索每个字段，我们可以在标签存在时检查并设置值。

作为人类，阅读像 int AddInts(int a, int b) 这样的函数时，您能够理解它是一个带有两个参数和 int 返回类型的函数。反射使我们能够读取函数的参数、返回类型及其名称。然而，这可能不足以用于操作。

反射允许您的代码基于分配给结构体或类成员的特性做出决策。一旦您的代码能够读取这些特性，您就能够应用逻辑并决定使用哪个函数。如果我们能够向函数或字段分配其他信息，我们就能更好地构思新方法，使代码更智能。

特性在使用前需要准备。自定义特性是一个继承自 System.Attribute 类的类。该类本身也被标记为用于定义自定义特性的特殊类。

## 8.10.4 多个特性

每个自定义特性都应具有特定性。您用来标记字段或函数的特殊指令或提示应针对特定用途。如果需要向类成员添加多个特性，则可以将它们堆叠。

```
[AttributeUsage(AttributeTargets.All, AllowMultiple = true, Inherited = true)]
```

添加 AllowMultiple = true 告诉特性，您可以在类成员上堆叠不同的特性。此外，我们还可以向此特性添加 Inherited = true 选项。这个类告诉任何检查此特性的内容，任何继承该成员的子类也将拥有相应的特性。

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

在使用中，上述 BaseThing 类同时标记了 Special 和 Superficial 特性。表面特性的 Inherited = false。这意味着从 BaseThing 继承的 SuperThing 不会拥有表面特性。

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

记录 BaseThing 上的自定义特性会揭示 Special 和 Superficial 特性。SuperThing 只有 Special 特性。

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

特性也应用到 BaseThing 上，形式为 [Special, Superficial]，其中名称的 Attribute 部分已被省略。Attribute 类的一个简单特性允许修剪特性名称的末尾。您仍然可以使用 SpecialAttribute，但 C# 允许使用名称中显而易见的部分单独使用。

为了简化，我们可以检查特性的类型并在找到时将其强制转换。强制转换后，我们可以提取预期信息并加以利用。在此示例中，我们只是查看简单的强制转换来查找特性。找到特性后，我们既拥有特性的信息，也拥有特性关联的类成员。

## 8.10.5 将特性付诸实践

为了使特性有用，我们可以创建不依赖于活动 Update() 函数的特殊类。MonoBehaviour 基类使它们更加可控。为了使这些类可控，我们使用一个 MonoBehaviour 类来检查并为更简单的类启动协程。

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

