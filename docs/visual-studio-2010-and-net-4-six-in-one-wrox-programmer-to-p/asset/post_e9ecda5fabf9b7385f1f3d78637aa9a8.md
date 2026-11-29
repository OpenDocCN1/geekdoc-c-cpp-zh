
| PROPERTY | DESCRIPTION |
| :--- | :--- |
| SelectedTabItemIndex | This integer index stores the index of the tab currently selected on the Start Page. |
| SelectedSubItem1Index, SelectedSubItem2Index, SelectedSubItem3Index, SelectedSubItem4Index | These integer properties allow providing up to four hierarchical levels under the Start Page tabs. Each property stores the index of the current selection at the related level. |
| DTE | This property allows you to access the root DTE object of Visual Studio (the root object of the Visual Studio run-time object model that can be used from extensions). |

While you are using these properties from XAML, you can use the {Binding} markups. However, to access them from code, you need a workaround.

Let's create a new Start Page extension so that you can see how these properties can be used programmatically. When this extension runs, it displays information about the context properties summarized in Table 5-5, as shown in Figure 5-32.

![](img/82380937858cf194794c233587bd3c1e_219_0.png)

FIGURE 5-32: The Start Page displaying context information

Create a new project with the Custom Start Page Template and name it ContextStartPage. Change the name of the MyControl tab in the StartPage.xaml file to “VS Context” (you’ll find this TabItem almost at the very end of the source file):

```
<TabItem Header="VS Context" Style="{DynamicResource StartPage.TabItemStyle}">
    <my:VSContextControl/>
</TabItem>
```

You are going to use a few interoperability types that can be found in the Microsoft.VisualStudio.Shell.Interop.10.0 assembly (it's deployed with Visual Studio 2010 SDK), so add a reference to it from the ContextStartPageControl project. Instead of displaying a simple text, the Start Page control will display information about the data context properties.

Rename the MyControl.xaml file to VSContextControl.xaml and the MyControl user control to VSContextControl. Change the body of the user control to encapsulate a ListBox control, as shown in Listing 5-7.

![](img/82380937858cf194794c233587bd3c1e_220_0.png)

## LISTING 5-7: VSContextControl.xaml

```
<UserControl x:Class="ContextStartPageControl.VSContextControl"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:vsfx="clr-namespace:Microsoft.VisualStudio.Shell;assembly=Microsoft.VisualStudio.Shell.10.0"
xmlns:ns="clr-namespace:ContextStartPageControl"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="300">
<Grid Background="{DynamicResource {x:Static vsfx:VsBrushes.StartPageBackgroundKey}}"
DataContextChanged="Grid_DataContextChanged">
<Border Margin="20" CornerRadius="10" BorderThickness="3"
BorderBrush="{DynamicResource {x:Static vsfx:VsBrushes.StartPageSeparatorKey}}"
VerticalAlignment="Stretch"
VerticalContentAlignment="Stretch"
TextBlock.Foreground="{DynamicResource {x:Static vsfx:VsBrushes.StartPageTextBodyKey}}">
<TextBlock DockPanel.Dock="Top" FontSize="18"
HorizontalAlignment="Center" Margin="0,8,0,16">
Visual Studio Context Values:</TextBlock>
<ListBox x:Name="ContextValues" HorizontalAlignment="Stretch"
Margin="8" BorderThickness="0" Background="Transparent">
<DataTemplate>
<StackPanel Orientation="Horizontal"
TextBlock.FontSize="14"
TextBlock.Foreground="{DynamicResource {x:Static vsfx:VsBrushes.StartPageTextBodyKey}}">
<TextBlock Text="{Binding Name}" />
<TextBlock Text=":" />
<TextBlock Text="{Binding Value}" FontStyle="Italic"
TextWrapping="Wrap" />
</StackPanel>
</DataTemplate>
</ListBox>
</Border>
</Grid>
</UserControl>
```

## LISTING 5-7 (continued)

```
</DockPanel>
</Border>
</Grid>
</UserControl>
```

Code file [VSContextControl.xaml] available for download at Wrox.com

This code does not contain anything special. Instead of using the default ListBox appearance, this source defines a simple ItemTemplate for the list box shown in Figure 5-32. Add the ContextItem.cs file to the ContextStartPageControl project to encapsulate information about context properties. This contains a very simple data object, as shown in Listing 5-8.

## LISTING 5-8: ContextItem.cs

```csharp
namespace ContextStartPageControl
{
    public class ContextItem
    {
        public ContextItem(string name, string value)
        {
            Name = name;
            Value = value;
        }
        public string Name { get; private set; }
        public string Value { get; private set; }
    }
}
```

Code file [ContextItem.cs] available for download at Wrox.com

The lion's share of the work is done in the code-behind file of the VSContextControl. It responds to the events when the control's DataContext property is set, or any of the properties behind the current data context change. When any of these changes occurs, the content of the ListBox is refreshed, as shown in Listing 5-9.

## LISTING 5-9: VSContextControl.xaml.cs

```csharp
using System.Windows;
using System.Windows.Controls;
using Microsoft.Internal.VisualStudio.PlatformUI;
using System.Linq;
namespace ContextStartPageControl
{
    public partial class VSContextControl : UserControl
    {
        public VSContextControl()
        {
            InitializeComponent();
        }

        private void Grid_DataContextChanged(object sender,
            DependencyPropertyChangedEventArgs e)
        {
            var context = e.NewValue as DataSource;
            if (context == null) return;
            context.PropertyChanged += ContextPropertyChanged;
            RefreshContext(context);
        }

        void ContextPropertyChanged(object sender,
            System.ComponentModel.PropertyChangedEventArgs e)
        {
            var context = sender as DataSource;
            if (context == null) RefreshContext(context);
        }

        private void RefreshContext(DataSource context)
        {
            ContextValues.Items.Clear();
            AddIntrinsicPropertyValue(context, "CustomizationEnabled");
            AddIntrinsicPropertyValue(context, "ClosePageOnOpenProject");
            AddIntrinsicPropertyValue(context, "ShowPageAtStartup");
            AddIntrinsicPropertyValue(context, "Source");
            AddIntrinsicPropertyValue(context, "ExtensionId");
            AddIntrinsicPropertyValue(context, "WebProjectsSupported");
            AddIntrinsicPropertyValue(context, "TeamFoundationClientSupported");
            AddDataSourcePropertyValue(context, "Links");
            AddDataSourcePropertyValue(context, "Background");
            AddDataSourcePropertyValue(context, "Race");
            AddIntrinsicPropertyValue(context, "SelectedProjects");
            AddIntrinsicPropertyValue(context, "SelectedTabItemIndex");
            AddIntrinsicPropertyValue(context, "SelectedSubItemIndex");
            AddIntrinsicPropertyValue(context, "SelectedSubItem2Index");
            AddIntrinsicPropertyValue(context, "SelectedSubItem3Index");
            AddIntrinsicPropertyValue(context, "SelectedSubItem4Index");
        }

        private void AddIntrinsicPropertyValue(DataSource source, string propName)
        {
            var prop = source.GetValue(propName);
            ContextValues.Items.Add(new ContextItem(propName, prop.ToString()));
        }

        private void AddDataSourcePropertyValue(DataSource source, string propName)
        {
            var props = source.GetValue(propName) as DataSource;
            if (props == null) return;
            var propNames = string.Concat(
                props.Properties.Select(prop => prop.Name + ";"));
            ContextValues.Items.Add(
                new ContextItem(propName, string.Format("Properties ({0}): {1}",
                props.Properties.Count(), propNames)));
        }
}
```

Code file [VSContextControl.xaml.cs] available for download at Wrox.com

The Grid_DataContextChanged method catches the event when the control's data context is set. This event is raised when Visual Studio parses the StartPage.xaml file and instantiates the LayoutRoot grid. The context can be accessed through the e.NewValue property, and its type should be an instance of the DataSource class (declared in the Microsoft.Internal.VisualStudio.PlatformUI namespace). The method body subscribes to the PropertyChanged event with the ContextPropertyChanged handler method. You can experiment with how the page responds to property changes. You can check or uncheck the “Close page after project load” and “Show page on startup” checkboxes. On the VS Context tab, the “CustomizationEnabled” and “ClosePageOnOpenProject” property values will change accordingly.

If either the data context or one of its properties is changed, the RefreshContext method will set up the list according to the current property values. The intrinsic properties (with Boolean or string values) are handled by the AddIntrinsicPropertyValue method, while other properties with DataSource values are displayed with the AddDataSourcePropertyValue method.

The DataSource class provides a GetValue method to query the value of the property named in its argument. The value returned by this method is a System.Object that can be cast to the native type behind the property. For all the intrinsic properties, the ToString() method retrieves the string representation of the property value, and so it can be directly displayed.

There are properties (for example, “Links”) that retrieve a DataSource when querying their values with GetValue. With the Properties enumeration — be aware, it is not a collection — you can obtain metadata-like type and name about the properties of the DataSource instance. As shown in Listing 5-9, the AddDataSourcePropertyValue simply concatenates these property names.

## Accessing the Visual Studio Object Model

Table 5-5 listed the DTE property as a part of the Start Page data context. Using this property, you can access the object model of Visual Studio. The root of this model is the DTE object (with the same name as its accessor property), and you can utilize it to programmatically carry out miscellaneous tasks with Visual Studio.
