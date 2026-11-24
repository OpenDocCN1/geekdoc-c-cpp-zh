root element.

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

You can also reference the Resources dictionary from code. Following the InitializeComponent call,