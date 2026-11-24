
```
<StackPanel Orientation="Horizontal">
    <Rectangle Name="Rectangle"
               Width="72"
               Height="72"
               Margin="6" />
    <StackPanel VerticalAlignment="Center">
        <TextBlock Name="txtBlkName"
                   FontSize="24" />
        <TextBlock Name="txtBlkRgb"
                   FontSize="18" />
    </StackPanel>
</StackPanel>
</Border>
</Grid>
</UserControl>
```

Notice that I've given it a Border with an explicit Width property and a Margin. I chose this width empirically based on the longest color name (LightGoldenrodYellow). Notice also that the BorderBrush is set to a predefined identifier, which will be black with a light theme and white with a dark theme. Themes are set on applications rather than libraries—indeed, a library has no App class to set a theme—so this brush will be based on the theme of the application that uses ColorItem.

We still haven't touched the ColorList3 application project. Despite the fact that they're in the same solution, this application project will need a reference to the library, so right-click the References item under the ColorList3 project and select Add Reference. In the Reference Manager dialog box, at the left select Solution (indicating you want an assembly in the same solution), click Petzold.Windows8.Controls, and click OK.

There is a distinct advantage to having both these projects in the same solution: whenever you build ColorList3, Visual Studio will also rebuild the Petzold.Windows8.Controls library if it's not up to date.

The BlankPage.xaml file in ColorList3 is the same as in the previous two projects. The code-behind file needs a using directive for the library, but otherwise it's the same as ColorList2:

```
Project: ColorList3 | File: BlankPage.xaml.cs
using System.Collections.Generic;
using System.Reflection;
using System.Windows.UI;
using Windows.UI.Xaml.Controls;
using Windows.UI.Xaml.Controls;
using Petzold.Windows8.Controls;
namespace ColorList3
{
    public sealed partial class BlankPage : Page
    {
        public BlankPage()
        {
            this.InitializeComponent();
        }
    }
}
```

```
IEnumerable<PropertyInfo> properties =
    typeof(Colors).GetTypeInfo().DeclaredProperties;

foreach (PropertyInfo property in properties)
{
    Color clr = (Color)property.GetValue(null);
    ColorItem clrItem = new ColorItem(property.Name, clr);
    stackPanel.Children.Add(clrItem);
}
}
}
```

![](img/9d61d99743d35bdf4f16b955a5508be2_139_0.png)

## The Wrap Alternative

Now let's use that library in another project. There are three ways to do it

- Method 1: Add a new application project to the same solution as the existing library: the ColorList3 solution, in this example. This is the easiest approach, and it certainly makes sense if the two applications are related some way.

Instead, I'm going to use one of the other two methods. These two methods both involve creating a new solution and application project, which I'll call ColorWrap. This project needs a reference to the Petzold.Windows8.Controls library.

- Method 2: Right-click the References item in the ColorWrap project, and select Add Reference. In the left column of the Reference Manager, select Browse, and then click the Browse button in the lower right corner. This will allow you to browse to the directory location where the Petzold.Windows8.Controls.dll file is located (which is the bin/Debug directory of the Petzold.Windows8.Controls project in the ColorList3 solution), and you can select that DLL.

The disadvantage to this method is that you're assuming that the library is complete and finished and that you won't need to make any changes. You're referencing a DLL rather than the project with its source code. However, in my experience the really big disadvantage to this method is that it doesn't work quite right with the current release of Windows 8 when there are XAML files involved.

That leaves us with:

- Method 3: In the ColorWrap solution, right-click the solution name and select Add an Existing Project. The existing project you want to add is the library. In the Add Existing Project dialog box, navigate to the Petzold.Windows8.Controls.csproj file. This is the C# project file maintained by Visual Studio in the ColorList3 solution. Select that project. The project is not copied! Instead, only a reference is created to that library project. Regardless, Visual Studio can still determine if the library needs to be rebuilt, and it performs that rebuild if necessary.

Now the Petzold.Windows8.Controls project is part of the ColorWrap solution, but the ColorWrap application project still needs a reference to the library. Right-click the References section under the ColorWrap project and select the library from the solution, just as you did in ColorList3.

It could be that you have two instances of Visual Studio running, perhaps with the ColorList3 and ColorWrap solutions loaded, both of which let you make changes to the Petzold.Windows8.Controls library. That's generally OK as long as you save or compile after making changes. If the same file is open in both instances of Visual Studio and you make changes to that file, the other instance of Visual Studio will notify you of changes when that file is saved to disk.

With these preliminaries out of the way, let's focus on the ColorWrap program, which demonstrates how to display these colors with a VariableSizedWrapGrid panel. Despite the name of this panel, it really wants all the items to be the same size, and that's why I added the explicit Width to the Border in ColorItem.

Like StackPanel, VariableSizedWrapGrid has an Orientation property and the default is Vertical. The first items in the Children collection are displayed in a column. The difference is that VariableSizedWrapGrid will use multiple columns, just like the Windows 8 start screen. This means that the default VariableSizedWrapGrid must be horizontally scrolled, so ScrollViewer properties must be set accordingly. Here's the XAML file:

Project: ColorWrap | File: BlankPage.xaml (excerpt)

```
<Grid Background="StaticResource ApplicationPageBackgroundBrush">
    <ScrollViewer HorizontalScrollBarVisibility="Visible"
        VerticalScrollBarVisibility="Disabled">
        <VariableSizedWrapGrid Name="wrapPanel" />
    </ScrollViewer>
</Grid>
```

The code-behind file is similar to the previous program except that now it puts the items into wrapPanel:

```
Project: ColorWrap | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    public BlankPage()
    {
        this.InitializeComponent();

        IEnumerable<PropertyInfo> properties = typeof(Colors).GetTypeInfo().DeclaredProperties;

        foreach (PropertyInfo property in properties)
        {
            Color clr = (Color)property.GetValue(null);
            ColorItem clrItem = new ColorItem(property.Name, clr);
            wrapPanel.Children.Add(clrItem);
        }
    }
}
```

And here it is:

![](img/9d61d99743d35bdf4f16b955a5508be2_141_0.png)

### The Canvas and Attached Properties

The final Panel derivative I’ll discuss in this chapter is the Canvas. In one sense, Canvas is the most “traditional” type of panel because it allows you to position elements at precise pixel locations. However, if you’ve scoured the properties defined by UIElement and FrameworkElement searching for a Location or Position or X or Y, you haven’t found one. Such a property does not exist because it doesn't have a generalized applicability. We've managed to make it this far without specifying pixel locations for positioning elements, and the only time one is needed is when the element is a child of a Canvas.

For that reason, Canvas itself defines the properties used to position elements relative to itself. These are a very special type of properties known as attached properties, and they are a subset of dependency properties. The attached properties defined by one class (Canvas in this example) are actually set on instances of other classes (children of the Canvas, in this case). The objects on which you set an attached property don't need to know what that property does or where it came from.

Let's see how this works. The TextOnCanvas project has a XAML file that contains a Canvas within the standard Grid. (You can alternatively replace the Grid with the Canvas.) The Canvas contains three

```
Project: TextOnCanvas | File: BlankPage.xaml (excerpt)
<Page
  x:Class="TextOnCanvas.BlankPage"
  FontSize="48">

  <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <Canvas>
      <TextBlock Text="Text on Canvas at (0, 0)"
                 Canvas.Left="0"
                 Canvas.Top="0" />

      <TextBlock Text="Text on Canvas at (200, 100)"
                 Canvas.Left="200"
                 Canvas.Top="100" />

      <TextBlock Text="Text on Canvas at (400, 200)"
                 Canvas.Left="400"
                 Canvas.Top="200" />
    </Canvas>
  </Grid>
</Page>
```

Here's the (rather unexciting) result:
