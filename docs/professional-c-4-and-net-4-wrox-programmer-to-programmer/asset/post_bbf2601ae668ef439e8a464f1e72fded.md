
to all available exports from the catalog. Because here multiple add-ins are dynamically loaded (the user can select the add-in to use), the Menu control is dynamically extended. The application iterates through all the calculator extensions, and a new MenuItem is created for each extension. The header of the MenuItem control contains a Label with the Title property of the extension and a CheckBox. The CheckBox will later be used to remove the export dynamically. The ToolTip property of the MenuItem is set to the Description property of the extender control. The Tag property is set to the extender control itself, which makes it easy to get the extender control when the menu item is selected. The click event of the MenuItem is set to the method ShowAddin(). This method invokes the GetUI() method of the extender control for displaying the control within a new TabItem of a TabControl.

```csharp
private void RefreshExtensions()
{
    catalog.Refresh();
    calcExtensionImport = new CalculatorExtensionImport();
    calcExtensionImport.ImportsSatisfied += (sender, e) =>
    {
        this.TextStatus.Text += String.Format("{0}", e.StatusMessage);
    };

    container.ComposeParts(calcExtensionImport);
    menuAddins.Items.Clear();
    foreach (var extension in calcExtensionImport.CalculatorExtensions)
    {
        var menuExtender = new StackPanel { Orientation = Orientation.Horizontal };
        menuExtender.Children.Add(new Label { Content = extension.Title });
        var menuCheck = new NewCheckBox { IsChecked = true };
        menuExtender.Children.Add(menuCheck);

        var menuItem = new MenuItem
        {
            Header = menuExtender,
            ToolTip = extension.Description,
            Tag = extension
        };
        menuCheck.Tag = menuItem;
        menuItem.Click += ShowAddin;
        menuAddins.Items.Add(menuItem);
    }
}

private void ShowAddin(object sender, RoutedEventArgs e)
{
    var mi = e.Source as MenuItem;
    var ext = mi.Tag as ICalculatorExtension;
    var headerPanel = new StackPanel { Orientation = Orientation.Horizontal };
    headerPanel.Children.Add(new Label { Content = ext.Title });
    var closeButton = new Button { Content = "X" };
    var ti = new TabItem { Header = headerPanel, Content = uiControl };
    closeButton.Click += delegate
    {
        tabExtensions.Items.Remove(ti);
    };
    headerPanel.Children.Add(closeButton);
    tabExtensions.SelectedIndex = tabExtensions.Items.Add(ti);
}
```

code snippet WPF Calculator/MainWindow.xaml.cs

To remove exports dynamically, the Unchecked event is set in the CheckBox control that's within the MenuItem header. The ICalculatorExtension can be accessed from the Tag property of MenuItem control because it was set in the previous code snippet. To remove a part from the container, a CompositionBatch object must be created that contains parts for removal. The RemovePart() method of the CompositionBatch class requires a ComposablePart object; there's no overload for attributed objects. With the help of the class AttributedModelServices from an attributed object, a ComposablePart can be created with the CreatePart() method. The CompositionBatch is then passed to the Compose() method of the CompositionContainer to remove the part from it:

```csharp
menuCheck.Unchecked += (sender1, e1) =>
{
    MenuItem mi = (sender1 as CheckBox).Tag as MenuItem;
    ICalculatorExtension ext = mi.Tag as ICalculatorExtension;
    ComposablePart part =
        AttributedModelServices.CreatePart(ext);
    var batch = new CompositionBatch();
    batch.RemovePart(part);
    container.Compose(batch);
    MenuItem parentMenu = mi.Parent as MenuItem;
    parentMenu.Items.Remove(mi);
};
```

> Removing parts is only possible if the AllowRecomposition property of the Import attribute is set to true.

With an export provider, you can get information on exports added and removed by implementing a handler to the ExportsChanged event. The parameter e of type ExportsChangedEventArgs contains a list of added exports and removed exports that are written to a TextBlock control:

```csharp
var container = new CompositionContainer(catalog);
container.ExportsChanged += (sender, e) =>
{
    var sb = new StringBuilder();
    foreach (var item in e.AddedExports)
    sb.AppendFormat("added export {0}\n", item.ContractName);
    foreach (var item in e.RemovedExports)
    sb.AppendFormat("removed export {0}\n", item.ContractName);
    this.TextStatus.Text += sb.ToString();
};
```

## CATALOGS

A catalog defines where MEF searches for requested parts. The sample application uses a DirectoryCatalog to load the assemblies with parts from a specified directory. With the DirectoryCatalog, you can get change information with the Changed event and iterate through all added and removed definitions. The DirectoryCatalog does not itself register to file system changes. Instead, you need to invoke the Refresh() method of the DirectoryCatalog, and if changes were made since the last read, the Changing and Changed events are fired.

```csharp
private void InitializeContainer()
{
    catalog = new DirectoryCatalog(Properties.Settings.Default.AddInDirectory);
    container = new CompositionContainer(catalog);
}
```

```csharp
catalog.Changed += (sender, e) =>
{
    var sb = new StringBuilder();
    foreach (var definition in e.AddedDefinitions)
    {
        foreach (var metadata in definition.Metadata)
        {
            sb.AppendFormat(
                "added definition with metadata - key: {0}, value: {1}\n", metadata.Key, metadata.Value);
        }
    }
    foreach (var definition in e.RemovedDefinitions)
    {
        foreach (var metadata in definition.Metadata)
        {
            sb.AppendFormat(
                "removed definition with metadata - key: {0}, value: {1}\n", metadata.Key, metadata.Value);
        }
    }
    this.TextStatus.Text += sb.ToString();
};
//...
```

code snippet WPF Calculator/MainWindow.xaml.cs

> To get immediate notification of new add-ins loaded to a directory, you can use the System.IO.FileSystemWatcher to register for changes on the add-in directory, and invoke the Refresh method of the DirectoryCatalog with the Changed event of the FileSystemWatcher.

The CompositionContainer just needs a ComposablePartCatalog to find parts. DirectoryCatalog derives from ComposablePartCatalog. Other catalogs are AssemblyCatalog, TypeCatalog, and AggregateCatalog. Let's compare all these catalogs:

- The DirectoryCatalog searches all parts within a directory.
- The AssemblyCatalog searches for parts directly within a referenced assembly. Contrary to the DirectoryCatalog, where assemblies might change in the directory during runtime, the AssemblyCatalog is immutable and parts cannot change.
- The TypeCatalog searches for imports within a list of types. IEnumerable<Type> can be passed to the constructor of this catalog.
- The AggregateCatalog is a catalog of catalogs. This catalog can be created from multiple ComposablePartCatalog objects and searches in all these catalogs. For example, you can create an AssemblyCatalog to search for imports within an assembly, two DirectoryCatalog objects to search in two different directories, and an AggregateCatalog that combines the three catalogs for import searches.

When running the sample application (see Figure 28-4), the SimpleCalculator add-in is loaded, and you can do some calculations with operations supported by the add-in. From the AddIns menu, you can start add-ins that implement the interface ICalculatorExtender and see the user interface from these add-ins in the tab control. Information about exports and changes in the directory catalog is shown with the status information at the bottom. You can also remove an ICalculatorExtender add-in from the add-in directory (while the application is not running), copy the add-in to the directory while the application is running, and do a refresh of the add-ins to see the new add-ins during runtime.

![](img/70ec1e507fa16a933b9a183760a019c9_830_0.png)

FIGURE 28-4

## SUMMARY

In this chapter, you read about a new technology in .NET 4: MEF. The MEF implementation uses attributes to find and connect add-ins. You saw how add-ins can be created and loaded and the possibilities for using interfaces or methods with exports. You learned how catalogs can be used to find add-ins dynamically and how to use containers with map imports to exports.

This book has another chapter on add-ins: online Chapter 50 is about MAF, which offers a better separation between hosts and add-ins via separate appdomains and separate processes, but also has a higher development cost.

The next chapter is on reading and writing files, directories, and the registry.
