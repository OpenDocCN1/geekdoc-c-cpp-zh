
Here is text in a Times New Roman font, as well as text in a 36-pixel height.

Here is some **bold** and here is some *italic* and here is some underlining and here is some **bold italic underline** and ***bigger and Red as well***

As you can see, the LineBreak element can arbitrarily break lines. In theory, the InlineUIContainer class allows you to embed any UIElement in the text (for example, Image elements), but it is not implemented. Try to use it, and you'll get the error “Value does not fall within the expected range.”

## Sharing Brushes (and Other Resources)

Suppose you have multiple TextBlock elements on a page, and you want several of them to have the same brush. If this is a SolidColorBrush, the repetitive markup is not too bad. However, if it’s a LinearGradientBrush, it gets messier. A LinearGradientBrush requires at least six tags, and all that repetitive markup becomes very painful, particularly if something needs to be changed.

The Windows Runtime has a feature called the “XAML resource” that lets you share objects among multiple elements. Sharing brushes is one common application of the XAML resource, but the most common is defining and sharing styles.

XAML resources are stored in a ResourceDictionary, a dictionary whose keys and values are both of type object. Very often, however, the keys are strings. Both FrameworkElement and Application define a property named Resources of type ResourceDictionary.

The SharedBrush project shows a typical way to share a LinearGradientBrush (and a couple other objects) among several elements on a page. Towards the top of the XAML file I’ve defined a Resources property element for the collection of resources for that page:

Project: SharedBrush File: BlankPage.xaml (excerpt)

```
<Page ... >
    <Page.Resources>
        <x:String x:Key="appName">Shared Brush App</x:String>
        <LinearGradientBrush x:Key="rainbowBrush">
            <GradientStop Offset="0" Color="Red" />
            <GradientStop Offset="0.17" Color="Orange" />
            <GradientStop Offset="0.33" Color="Yellow" />
            <GradientStop Offset="0.5" Color="Green" />
            <GradientStop Offset="0.67" Color="Blue" />
            <GradientStop Offset="0.83" Color="Indigo" />
            <GradientStop Offset="1" Color="Violet" />
        </LinearGradientBrush>

        <FontFamily x:Key="fontFamily">Times New Roman</FontFamily>

        <x:Double x:Key="fontSize">96</x:Double>
    </Page.Resources>
</Page>
```

Often the definition of resources near the top of a XAML file is referred to as a “resources section.” This particular Resources dictionary is initialized with four items of four different types: String, LinearGradientBrush, FontFamily, and Double. Notice the “x” prefix on String and Double. These are .NET primitive types, of course, but they are not Windows Runtime types, and hence they are not in the default XAML namespace. The x:Boolean and x:Int32 types are also available.

Also notice that each of these objects has an x:Key attribute. The x:Key attribute is valid only in a Resources dictionary. As the name suggests, the x:Key attribute is the key for that item in the dictionary.

In the body of the XAML file, an element references the resource by using this key in some special markup called a XAML markup extension.

There are just a few XAML markup extensions, and you’ll always recognize them by curly braces. The markup extension for referencing a resource consists of the keyword StaticResource and the key name. In fact, you’ll already seen the StaticResource markup extension numerous times: it provides the standard Grid with a background brush. The rest of this XAML file uses StaticResource to obtain items defined in the Resources dictionary:

Project: SharedBrush | File: BlankPage.xaml (excerpt)

```
<Page ... >
    ...
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <TextBlock Text="{StaticResource appName}"
            FontSize="48"
            HorizontalAlignment="Center"
            VerticalAlignment="Center" />

        <TextBlock Text="Top Text"
            Foreground="{StaticResource rainbowBrush}"
            FontFamily="{StaticResource fontFamily}"
            FontSize="{StaticResource fontSize}"
            HorizontalAlignment="Center"
            VerticalAlignment="Top" />

        <TextBlock Text="Left Text"
            Foreground="{StaticResource rainbowBrush}"
            FontFamily="{StaticResource fontFamily}"
            FontSize="{StaticResource fontSize}"
            HorizontalAlignment="Left"
            VerticalAlignment="Center" />

        <TextBlock Text="Right Text"
            Foreground="{StaticResource rainbowBrush}"
            FontFamily="{StaticResource fontFamily}"
            FontSize="{StaticResource fontSize}"
            HorizontalAlignment="Right"
            VerticalAlignment="Center" />

        <TextBlock Text="Bottom Text"
            Foreground="{StaticResource rainbowBrush}"
            FontFamily="{StaticResource fontFamily}"
            FontSize="{StaticResource fontSize}"
            HorizontalAlignment="Center"
            VerticalAlignment="Bottom" />
    </Grid>
</Page>
```

Here's the result

![](img/6954614f8f991964a7238f0df4510617_55_0.png)

A few notes:

Referencing the same three resources in four TextBlock elements cries out for a more efficient approach, namely a style, which I’ll discuss later in this chapter.

Resources must be defined in a XAML file lexically preceding their use. This is why it’s most common for the Resources dictionary to be near the top of a XAML file and most conveniently defined on the root element.

However, every FrameworkElement descendant can support a Resources dictionary, so you might include them further down the visual tree. The keys must be unique within any Resources dictionary, but you can use duplicate keys in other Resources dictionaries. When the XAML parser encounters a StaticResource markup extension, it begins searching up the visual tree for a Resources dictionary with a matching key and it uses the first one it encounters. You can effectively override the values of Resources keys with those in more local dictionaries.

If the XAML parser cannot find a matching key by searching up the visual tree, it checks the Resources dictionary in the Application object. The App.xaml file is an ideal place for defining resources that are used throughout the application. To use a bunch of resources across multiple applications, you can define them in a separate XAML file with a root element of ResourceDictionary. Include that file in a project, reference it in the App.xaml file, and you can then use items in that dictionary.

Indeed, an example is already provided for you in the standard Visual Studio projects for Metro style applications. The Common folder contains a file named StandardStyles.xaml that has a root element of ResourceDictionary.

```
<ResourceDictionary
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">
...
</ResourceDictionary>
```

This file is referenced in the standard App.xaml file. In fact, referencing this resources collection is just about all that the standard App.xaml file does:

```
<Application
    x:Class="SharedBrush.App"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:SharedBrush">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Common/StandardStyles.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

You can include your own collections of resources by inserting additional ResourceDictionary tags in the MergedDictionaries collection. Or you can include your own resources directly in the App object's Resources dictionary.

You can also reference the Resources dictionary from code. Following the InitializeComponent call, you can retrieve an item from the dictionary with an indexer:

`FontFamily fntfam = this.Resources["FontFamily"] as FontFamily;`

Now try this: Comment out the “FontFamily” entry in the BlankPage.xaml file, but add that item to the dictionary in the BlankPage constructor prior to the InitializeComponent call:

`this.Resources.Add("FontFamily", new FontFamily("Times New Roman"));`

When the XAML file is parsed by InitializeComponent, this object will be available within this XAML file.

At the time of this writing, the ResourceDictionary class does not define a public method that searches up the visual tree for dictionaries in ancestor classes. If you need something like that to search for resources in code, you can easily write it yourself by “climbing the visual tree” using the Parent property defined by FrameworkElement or the VisualTreeHelper class defined in the Windows.UI.Xaml.Media namespace. The Application object for the application is available from the static Application.Current property.

The predefined resources (such as the ApplicationPageBackgroundBrush referenced by the Grid) don’t seem to be to programmatically enumerable. Nor are they documented. However, in Visual Studio you can see a list of the predefined brushes by clicking the Grid in the BlankPage.xaml file and viewing the available Background brush identifiers in the Properties view in the lower-right corner of Visual Studio.

After ApplicationPageBackgroundBrush, the next most important predefined resource identifier is ApplicationTextBrush, which is black in the light theme, and white in the dark theme. If you need a color to properly contrast with the background (as I will shortly), this is it. The Control.HighlightBrush is also convenient for a splash of color that contrasts with both the background and foreground.

## Resources Are Shared

Are resource objects truly shared among the elements that reference them? Or are separate instances created for each StaticResource reference?

Try inserting the following code after the InitializeComponent call in the SharedBrush.xaml.cs file:

```
TextBlock txtblk = (this.Content as Grid).Children[1] as TextBlock;
LinearGradientBrush brush = txtblk.Foreground as LinearGradientBrush;
brush.StartPoint = new Point(0, 1);
brush.EndPoint = new Point(0, 0);
```

This code references the LinearGradientBrush of the second TextBlock in the Children collection of the Grid and changes the StartPoint and EndPoint properties. Lo and behold, all the TextBlock elements referencing that LinearGradientBrush are affected:
