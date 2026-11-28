

```
private string nameField;
private System.DateTime dateOfBirthField;
// <remarks/>
public string name {
    get {
        return this.nameField;
    }
    set {
        this.nameField = value;
    }
}
```

```
// <remarks/>
[System.Xml.Serialization.XmlAttributeAttribute()]
public System.DateTime dateOfBirth {
    get {
        return this.dateOfBirthField;
    }
    set {
        this.dateOfBirthField = value;
    }
}
```

.NET 框架中最后一种序列化类型是二进制序列化。顾名思义，这种序列化不会产生 XML 输出。序列化后的对象表示为字节二进制流，没有文本表示形式。

要使某个类型能够通过二进制序列化进行序列化，必须使用 Serializable 特性进行标注：

```
[Serializable]
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age
    {
        get {
            var today = DateTime.Today;
            var age = today.Year - dateOfBirth.Year;
            if (dateOfBirth.AddYears(age) > today)
            {
                age--;
            }
            return age;
        }
    }

    protected DateTime dateOfBirth;

    public Person(string firstName, string lastName, DateTime dateOfBirth)
    {
        FirstName = firstName;
        LastName = lastName;
        this.dateOfBirth = dateOfBirth;
    }
}
```

这种序列化基于反射。它会自动包含完整的类名和程序集名称，以及所有（公共和非公共）属性和字段。由于使用了反射，序列化器并不针对特定类型，同一个实例可用于所有类型的序列化和反序列化。

```
var formatter = new BinaryFormatter();

using (var stream = File.Create(path))
{
    formatter.Serialize(stream, person);
}
```

```
using (var stream = File.OpenRead(path)) {
    var deserialized = (Person)formatter.Deserialize(stream);
}
```

只要图中所有类型都标注了 Serializable 特性，序列化器就能处理完整的对象图，包括循环引用。

要将字段或属性排除在序列化之外（例如，因为它包含敏感或冗余数据），必须使用 NonSerialized 特性进行标注：

```csharp
[Serializable]
public class PersonCustomized
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public int Age
    {
        get
        {
            var today = DateTime.Today;
            var age = today.Year - dateOfBirth.Year;
            if (dateOfBirth.AddYears(age) > today)
                age--;
            return age;
        }
    }

    protected DateTime dateOfBirth;
    [NonSerialized]
    private string password;

    public PersonCustomized(string firstName, string lastName, DateTime dateOfBirth)
    {
        FirstName = firstName;
        LastName = lastName;
        this.dateOfBirth = dateOfBirth;
    }

    public void SetPassword(string newPassword)
    {
        password = newPassword;
    }
}
```

由于其自动化特性，反序列化由对象类型的不同版本（更新或更旧）序列化而来的对象可能会带来问题。有一些工具可以更好地处理这些场景：

- 可以使用 OptionalField 特性，在数据中缺少某个字段时仍允许反序列化。
- 在序列化或反序列化之前或之后要调用的方法可以用特性进行标注（OnSerializing、OnSerialized、OnDeserializing 和 OnDeserialized）。

关于这些内容的更多细节超出了本书的范围。如果你感兴趣，可以查阅在线文档。

二进制序列化是 .NET 远程处理（.NET remoting）的基础——.NET remoting 是用于 .NET 进程之间丰富且高效通信的框架。这也是仍然推荐使用二进制序列化的唯一场景。随着 WCF 成为 .NET remoting 更现代的替代品，如今二进制序列化的使用应仅限于维护遗留代码。

当然，如今还有许多其他正在使用的序列化格式。由于 .NET 框架没有对它们的内置支持，在这些情况下需要使用第三方库，例如：

- Json.NET 用于 JSON 序列化（常用于 REST 服务）
- Protobuf-net 用于配合协议缓冲区使用——Google 的高度优化的序列化格式。

## Q74. 什么是反射，是什么让它成为可能？

反射是一组 API，可用于在运行时获取有关类型的信息。这是可能的，因为包含已编译 .NET 代码的程序集还包含详细描述所有已声明类型的元数据。反射 API 使用这些元数据返回所请求的信息。

例如，可以确定任何实例的类型：

```
var text = "Sample text";
var type = text.GetType();
Console.WriteLine(type.FullName); // System.String
```

FullName 属性返回类型的完全限定名，即其命名空间和类型名。这也适用于泛型类型：

```
var dictionary = new Dictionary<int, string>();

var type = dictionary.GetType();

Console.WriteLine(type.FullName);
```

在这种情况下，响应更复杂：

```
System.Collections.Generic.Dictionary`2[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089],[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
```

反引号符号（`）后的数字表示泛型类型参数的数量（在本例中为两个）。这些参数的类型列在方括号内，并用逗号分隔。每个类型都封装在自己的那一对方括号内。类型参数的完全限定类型名后面跟着声明它的程序集的标识。

还可以在运行时使用更具体的 API 访问这些详细信息：

```
Console.WriteLine(type.IsGenericType); // True
Console.WriteLine(type.GenericTypeArguments.Length); // 2
Console.WriteLine(type.GenericTypeArguments[0].FullName); // System.Int32
Console.WriteLine(type.GenericTypeArguments[1].FullName); // System.String
```

还可以在运行时根据类型名创建类型的实例：

```
var type = Type.GetType("System.String");
var instance = Activator.CreateInstance(type, 'a', 5);
Console.WriteLine(instance); // aaaaa
```

CreateInstance 方法的参数（第一个参数除外）会作为用于创建实例的构造函数的参数传递。

这也适用于泛型类型，但代码会变得更复杂，因为还必须指定泛型类型参数：

```
var typeDefinition = Type.GetType("System.Collections.Generic.Dictionary`2");
var argumentType1 = Type.GetType("System.Int32");
var argumentType2 = Type.GetType("System.String");
var genericType = typeDefinition.MakeGenericType(argumentType1, argumentType2);
var instance = Activator.CreateInstance(genericType);
```

关于类型还有更多信息可用，例如其基类型（注意，我也可以使用 `typeof` 运算符在没有实例的情况下获取类型的信息）：

```
var type = typeof(List<int>);
Console.WriteLine(type.BaseType.FullName); // System.Object
```

如果该类型派生自某个基类型（不同于常见的 object 基类型），我可以使用每个基类型的 `BaseType` 属性沿继承层次结构向上导航。

还可以访问类型所实现的接口的信息：

```
var type = typeof(List<int>);
var interfaces = type.GetInterfaces();

foreach (var interfaceType in interfaces)
{
    Console.WriteLine(interfaceType.FullName);
}
```

上面的代码将列出 List<int> 类型实现的所有接口：

```
System.Collections.Generic.IList`1[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Collections.Generic.ICollection`1[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.Collections.Generic.IEnumerable`1[System.Int32,
```

