
| 颜色 | 值 |
|-------|-------|
| GreenYellow | FF FF AD FF |
| Honeydew | FF F0 FF F0 |
| HotPink | FF FF 69 B4 |
| IndianRed | FF CD 5C 5C |
| Indigo | FF 4B 00 82 |
| Ivory | FF FF FF F0 |
| Khaki | FF F0 E6 8C |
| Lavender | FF E6 E6 FA |
| LavenderBlush | FF FF F0 F5 |
| LawnGreen | FF 7C FC 00 |
| LemonChiffon | FF FF AC CD |
| LightBlue | FF AD D8 E6 |
| LightCoral | FF F0 80 80 |
| LightCyan | FF E0 FF FF |
| LightGoldenrodYellow | FF FA FA D2 |
| LightGray | FF D3 D3 D3 |
| LightGreen | FF 90 EE 90 |
| LightPink | FF FF B6 C1 |
| LightSalmon | FF FA 80 7A |
| LightSeaGreen | FF 20 B2 AA |
| LightSkyBlue | FF 87 CE FA |
| LightSlateGray | FF 77 88 99 |
| LightSlateBlue | FF 80 C4 DE |
| LightYellow | FF FF FF E0 |

当然，你也可以用手指或鼠标滚动它。

在使用该程序的过程中，你会发现 ScrollViewer 对手指移动具有出色的流畅响应，包括惯性和回弹效果。几乎所有滚动需求你都会想使用 ScrollViewer。你会发现，许多带有滚动功能的控件——例如即将在后续章节中介绍的 ListBox 和 GridView——内置了这个 ScrollViewer。如果这个相同的 ScrollViewer 被用在 Windows 8 开始屏幕上，我也不会感到惊讶。

能够同时看到实际颜色以及它们的名称和值，不是很棒吗？这一改进即将推出！

在这本书中，我已经多次向你展示了部分类层次结构。你可能已经发现，每个类的文档仅显示祖先类层次结构，而不显示派生类，因此你可能好奇我是如何为这些页面组装类层次结构的。它们来自分我编写的一个名为 DependencyObjectClassHierarchy 的程序，该程序使用 ScrollViewer 和 StackPanel 来显示所有从 DependencyObject 派生的类。

该 XAML 文件与前一个文件类似，只是我指定了更小的字体：

项目：DependencyObjectClassHierarchy | 文件：BlankPage.xaml（摘录）

```
<Page
    x:Class="DependencyObjectClassHierarchy.BlankPage"
    ...
>
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <ScrollViewer>
            <StackPanel Name="stackPanel" />
        </ScrollViewer>
    </Grid>
</Page>
```

该程序构建一个类及其派生类的树。每个节点是一个特定的类及其直接派生类的集合，因此我向项目中添加了另一个代码文件，用于表示此节点的类：

项目：DependencyObjectClassHierarchy | 文件：ClassAndSubclasses.cs

```
using System;
using System.Collections.Generic;
namespace DependencyObjectClassHierarchy
{
    class ClassAndSubclasses
    {
        public ClassAndSubclasses(Type parent)
        {
            this.Type = parent;
            this.Subclasses = new List<ClassAndSubclasses>();
        }
        public Type Type { protected set; get; }
        public List<ClassAndSubclasses> Subclasses { protected set; get; }
    }
}
```

正如可以使用反射获取类定义的所有属性一样，你也可以使用反射获取程序集中定义的所有公共类。这些类可从 Assembly 对象的 ExportedTypes 属性中获得。这是简单的部分。困难的部分是获取你需要的所有 Assembly 对象。从概念上讲，Windows Runtime 中的每个命名空间都与同名的程序集相关联。如果你知道在特定程序集中定义的某个类，则定义该类的程序集可从该类的 TypeInfo 对象的 Assembly 属性中获得。

为了编写这个程序，我必须找出哪些命名空间包含从 DependencyObject 派生的类，然后从每个命名空间中选取一个示例类。这就是这里长长的 AddToClassList 调用列表的目的（我不能保证我全部都包含了）：

项目：DependencyObjectClassHierarchy | 文件：BlankPage.xaml.cs（摘录）

```
public sealed partial class BlankPage : Page
{
    Type rootType = typeof(DependencyObject);
    TypeInfo rootTypeInfo = typeof(DependencyObject).GetTypeInfo();
    List<Type> classes = new List<Type>();
    Brush highlightBrush;
    public BlankPage()
    {
        this.InitializeComponent();
        highlightBrush = this.Resources["ControlHighlightBrush"] as Brush;
        // Accumulate all the classes that derive from DependencyObject
        AddToClassList(typeof(Windows.UI.Xaml.DependencyObject));
        AddToClassList(typeof(Windows.UI.Xaml.Automation.Peers.AppBarAutomationPeer));
        AddToClassList(typeof(Windows.UI.Xaml.Automation.Provider.IRawElementProviderSimple));
        AddToClassList(typeof(Windows.UI.Xaml.Controls.Button));
        AddToClassList(typeof(Windows.UI.Xaml.Controls.Primitives.ButtonBase));
        AddToClassList(typeof(Windows.UI.Xaml.Data.Binding));
        AddToClassList(typeof(Windows.UI.Xaml.Input.FocusManager));
        AddToClassList(typeof(Windows.UI.Xaml.Input.FocusManager));
        AddToClassList(typeof(Windows.UI.Xaml.Media.Brush));
        AddToClassList(typeof(Windows.UI.Xaml.Media.Animation.BackEase));
        AddToClassList(typeof(Windows.UI.Xaml.Media.Imaging.BitmapImage));
        AddToClassList(typeof(Windows.UI.Xaml.Printing.PrintDocument));
        AddToClassList(typeof(Windows.UI.Xaml.Shapes.Ellipse));

        // Sort them alphabetically by name
        classes.Sort((t1, t2) =>
        {
            return String.Compare(t1.GetTypeInfo().Name, t2.GetTypeInfo().Name);
        });

        // Put all these sorted classes into a tree structure
        ClassAndSubclasses rootClass = new ClassAndSubclasses(rootType);
        AddToTree(rootClass, classes);

        // Display the tree using TextBlock's added to StackPanel
        Display(rootClass, 0);
    }
}
```

```
void AddToClassList(Type sampleType)
{
    Assembly assembly = sampleType.GetTypeInfo().Assembly;

    foreach (Type type in assembly.ExportedTypes)
    {
        TypeInfo typeInfo = type.GetTypeInfo();

        if (typeInfo.IsPublic && rootTypeInfo.IsAssignableFrom(typeInfo))
            classes.Add(type);
    }
}
```

```
void AddToTree(ClassAndSubclasses parentClass, List<Type> classes)
{
    foreach (Type type in classes)
    {
        Type baseType = type.GetTypeInfo().BaseType;

        if (baseType == parentClass.Type)
        {
            ClassAndSubclasses subClass = new ClassAndSubclasses(type);
            parentClass.Subclasses.Add(subClass);

            AddToTree(subClass, classes);
        }
    }
}
```

```
void Display(ClassAndSubclasses parentClass, int indent)
{
    TypeInfo typeInfo = parentClass.Type.GetTypeInfo();

    // Create TextBlock with name
    TextBlock txtblk = new TextBlock();
    txtblk.Inlines.Add(new Run { Text = new string(' ', 8 * indent) });
    txtblk.Inlines.Add(new Run { Text = typeInfo.Name });

    // Indicate if the class is sealed
    if (typeInfo.IsSealed)
    {
        txtblk.Inlines.Add(new Run
        {
            Text = " (sealed)",
            Foreground = highlightBrush
        });
    }

    // Indicate if the class can't be instantiated
    IEnumerable<ConstructorInfo> constructorInfos = typeInfo.DeclaredConstructors;
    int publicConstructorCount = 0;

    foreach (ConstructorInfo constructorInfo in constructorInfos)
    {
        if (constructorInfo.IsPublic)
        {
            publicConstructorCount += 1;
        }
    }

    if (publicConstructorCount == 0)
    {
        txtblk.Inlines.Add(new Run
        {
            Text = " (non-instantiable)",
            Foreground = highlightBrush
        });
    }

    // Add to the StackPanel
    stackPanel.Children.Add(txtblk);

    // Call this method recursively for all subclasses
    foreach (ClassAndSubclasses subclass in parentClass.Subclasses)
    {
        Display(subclass, indent + 1);
    }
}
```

请注意，每个类的 TextBlock 是通过向其 Inlines 集合添加 Run 项来构建的。

为类层次结构显示其他信息有时很有用，因此程序还会检查类是否标记为 sealed 以及是否可以实例化。在 Windows Presentation Foundation 和 Silverlight 中，无法实例化的类通常定义为 abstract。在 Windows Runtime 中，它们则使用 protected 构造函数。

以下是带有 Panel 派生类的类层次结构部分：
