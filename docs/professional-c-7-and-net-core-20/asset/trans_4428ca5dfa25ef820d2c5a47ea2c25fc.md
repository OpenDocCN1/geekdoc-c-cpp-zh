

```xml
<TextBlock Grid.Row="1" Grid.Column="2"
    Text="{x:Bind CultureData.RegionInfo.ISOCurrencySymbol, Mode=OneWay}" />
<TextBlock Grid.Row="2" Grid.Column="1" Text="Is Metric"
    Visibility="{x:Bind CultureData.RegionInfo.IsMetric, Mode=OneWay}" />
</Grid>
```

启动应用程序时，可以在树视图中查看所有可用的区域性，选择一个区域性将列出其特征，如图 27-6 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_913_0.png)

## 排序

示例 SortingDemo 使用以下命名空间：

- System
- System.Collections
- System.Collections.Generic
- System.Globalization

字符串排序因区域性而异。默认用于比较字符串以进行排序的算法是特定于区域性的。例如，在芬兰语中，字符 V 和 W 被视为相同。为了使用芬兰语排序演示此行为，以下代码创建了一个小型示例控制台应用程序，其中一些美国州以未排序的方式存储在数组中。

此处显示的 DisplayNames 方法用于在控制台上显示数组或集合的所有元素（代码文件 SortingDemo/Program.cs）：

```
public static void DisplayNames(string title, IEnumerable<string> names)
{
    Console.WriteLine(title);
    Console.WriteLine(string.Join("-", names));
    Console.WriteLine();
}
```

在 Main 方法中，在使用一些美国州创建数组后，将线程属性 CurrentCulture 设置为芬兰语区域性，以便随后的 Array.Sort 使用芬兰语排序顺序。调用 DisplayNames 方法将在控制台上显示所有州：

```
public static void Main()
{
    string[] names = { "Alabama", "Texas", "Washington", "Virginia",
        "Wisconsin", "Wyoming", "Kentucky", "Missouri", "Utah",
        "Hawaii", "Kansas", "Louisiana", "Alaska", "Arizona"};
    CultureInfo.CurrentCulture = new CultureInfo("fi-FI");
    Array.Sort(names);
    DisplayNames("Sorted using the Finnish culture", names);
    //...
}
```

以芬兰语排序顺序首次显示一些美国州后，数组将再次排序。如果您希望排序与用户的区域性无关（这在将排序后的数组发送到服务器或将其存储在某处时很有用），可以使用不变区域性。

您可以通过向 Array.Sort 传递第二个参数来实现这一点。Sort 方法期望第二个参数为实现 IComparer 的对象。System.Collections 命名空间中的 Comparer 类实现了 IComparer。Comparer.DefaultInvariant 返回一个 Comparer 对象，该对象使用不变区域性来比较数组值，以实现与区域性无关的排序：

```
public static void Main()
{
    // ...
    // sort using the invariant culture
    Array.Sort(names, System.Collections.Comparer.DefaultInvariant);
    DisplayNames("Sorted using the invariant culture", names);
}
```

程序输出显示使用芬兰语和与区域性无关的区域性时的排序结果不同——使用不变排序时，Virginia 在 Washington 之前，而使用芬兰语时则相反：

- 使用芬兰语区域性排序
- Alabama-Alaska-Arizona-Hawaii-Kansas-Kentucky-Louisiana-Missouri-Texas-Utah-Virginia-Washington-Wisconsin-Wyoming
- 使用不变区域性排序
- Alabama-Alaska-Arizona-Hawaii-Kansas-Kentucky-Louisiana-Missouri-Texas-Utah-Virginia-Washington-Wisconsin-Wyoming

> 注意 如果对集合的排序应与区域性无关，则必须使用不变区域性对集合进行排序。在将排序结果发送到服务器或将其存储在文件中时，这尤其有用。要向用户显示排序后的集合，最好使用用户的区域性对其进行排序。

除了与区域性相关的格式和度量系统外，文本和图片可能因区域性而异。资源正是用于此目的。

## 资源

您可以将图片或字符串表等资源放入资源文件或卫星程序集中。在本地化应用程序时，此类资源非常有用，.NET 具有内置支持来查找本地化资源。在了解如何使用资源来本地化应用程序之前，以下部分将解释如何在不考虑语言方面的情况下创建和读取资源。

## 资源读取器和写入器

与完整的 .NET 版本相比（在撰写本文时），.NET Core 中的资源读取器和写入器功能有限。但是，对于许多场景（包括多平台支持），所需的功能是可用的。

CreateResource 示例应用程序动态创建资源文件并从文件中读取资源。此示例使用以下命名空间：

- System
- System.Collections
- System.IO
- System.Resources

ResourceWriter 使您能够创建二进制资源文件。写入器的构造函数需要一个使用 File 类创建的 Stream。您通过使用 AddResource 方法添加资源（代码文件 CreateResource/Program.cs）：

```
private const string ResourceFile = "Demo.resources";
public static void CreateResource()
{
    FileStream stream = File.OpenWrite(ResourceFile);
    using (var writer = new ResourceWriter(stream))
    {
        writer.AddResource("Title", "Professional C#");
        writer.AddResource("Author", "Christian Nagel");
        writer.AddResource("Publisher", "Wrox Press");
    }
}
```

要读取二进制资源文件中的资源，可以使用 ResourceReader。读取器的 GetEnumerator 方法返回一个 IDictionaryEnumerator，该枚举器在以下 foreach 语句中用于访问资源的键和值：

```
public static void ReadResource()
{
    FileStream stream = File.OpenRead(ResourceFile);
    using (var reader = new ResourceReader(stream))
    {
        foreach (DictionaryEntry resource in reader)
        {
            Console.WriteLine($"[{resource.Key}] ({resource.Value})");
        }
    }
}
```

运行应用程序将返回已写入二进制资源文件的键和值。如下一节所示，您还可以使用命令行工具——资源文件生成器 (resgen)——来创建和转换资源文件。

### 使用资源文件生成器

资源文件可以包含图片和字符串表等项。资源文件是使用普通文本文件或使用 XML 的 .resx 文件创建的。本节从一个简单的文本文件开始。

您可以使用普通文本文件创建嵌入字符串表的资源。文本文件将字符串分配给键。键是程序可用于获取值的名称。键和值中都允许使用空格。

此示例显示文件 Wrox.ProCSharp.Localization.MyResources.txt 中的一个简单字符串表：

```
Title = Professional C#
Chapter = Localization
Author = Christian Nagel
Publisher = Wrox Press
```

> 注意 保存包含 Unicode 字符的文本文件时，必须使用适当的编码保存文件。要选择 UTF8 编码，请使用"另存为"对话框。

您可以使用资源文件生成器 (Resgen.exe) 实用程序从 Wrox.ProCSharp.Localization.MyResources.txt 创建资源文件。键入以下行

```
resgen Wrox.ProCSharp.Localization.MyResources.txt
```

这将创建文件 Wrox.ProCSharp.Localization.MyResources.resources。生成的资源文件可以作为外部文件添加到程序集中，或嵌入到 DLL 或 EXE 中。Resgen 还支持创建基于 XML 的 .resx 资源文件。构建 XML 文件的一种简单方法是使用 Resgen 本身：

```
resgen Wrox.ProCSharp.Localization.MyResources.txt
Wrox.ProCSharp.Localization.MyResources.resx
```

此命令创建 XML 资源文件 Wrox.ProCSharp.Localization.MyResources.resx。Resgen 支持强类型资源。强类型资源由访问资源的类表示。您可以使用 Resgen 实用程序的 /str 选项创建该类：

```
resgen /str:C#, Wrox.ProCSharp.Localization.MyResources.resources.cs
Wrox.ProCSharp.Localization.MyResources.resx
```

使用 /str 选项时，按顺序定义源代码的语言、命名空间、类名和文件名。

### 将资源文件与 ResourceManager 配合使用

默认情况下，资源文件嵌入在程序集中。您可以自定义此行为——例如，通过在项目文件的 ItemGroup 中添加带有 Remove 属性的 EmbeddedResource 元素来从程序集中删除资源，如下所示：

```
<ItemGroup>
    <EmbeddedResource Remove="Resources\\Messages.de.resx" />
</ItemGroup>
```

