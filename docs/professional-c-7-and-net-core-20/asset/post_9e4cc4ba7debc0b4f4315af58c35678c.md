
In the method SetupCultures, you get all cultures from the static method CultureInfo.GetCultures. Passing CultureTypes.AllCultures to this method returns an unsorted array of all available cultures. The result is sorted by the name of the culture. With the result of the sorted cultures, a collection of CultureData objects is created and the CultureInfo and SubCultures properties are assigned. With the result of this, a dictionary is created to enable fast access to the culture name.

For the data that should be shown in the UI, a list of CultureData objects is created that contains all the root cultures for the tree view after the foreach statement is completed. Root cultures can be verified to determine whether they have the invariant culture as their parent. The invariant culture has the Locale Identifier (LCID) 127. Every culture has its own unique identifier that can be used for a fast verification. In the code snippet, root cultures are added to the rootCultures collection within the block of the if statement. If the culture has the invariant culture as its parent, it is a root culture.

If the culture does not have a parent culture, it is added to the root nodes of the tree. To find parent cultures, all cultures are remembered inside a dictionary. (See Chapter 10, “Collections,” for more information about dictionaries, and Chapter 8, “Delegates, Lambdas, and Events,” for details about lambda expressions.) If the culture iterated is not a root culture, it is added to the SubCultures collection of the parent culture. The parent culture can be quickly found by using the dictionary. In the last step, the root cultures are made available to the UI by assigning them to the RootCultures property (code file WpfCultureDemo/Cultures/ViewModel.cs).

```csharp
private void SetupCultures()
{
    var cultureDataDict = cultureInfo.GetCultures(CultureTypes.AllCultures)
        .OrderBy(c => c.Name)
        .Select(c => new CultureData
        {
            CultureInfo = c,
            SubCultures = new List<CultureData>()
        })
        .ToDictionary(c => c.CultureInfo.Name);
    var rootCultures = new List<CultureData>();
    foreach (var cd in cultureDataDict.Values)
    {
        if (cd.CultureInfo.Parent.LCID == 127)
        {
            rootCultures.Add(cd);
        }
        else
        {
            if (cultureDataDict.TryGetValue(cd.CultureInfo.Parent.Name,
                out CultureData parentCultureData))
            {
                parentCultureData.SubCultures.Add(cd);
            }
            else
            {
                throw new InvalidOperationException(
                    "parent culture not found");
            }
        }
    }
    foreach (var rootCulture in rootCultures.OrderBy(
        cd => cd.CultureInfo.EnglishName))
    {
        RootCultures.Add(rootCulture);
    }
}

public IList<CultureData> RootCultures { get; } = new List<CultureData>();
```

Now let's get into the XAML code for the display. A TreeView is used to display all the cultures. For the display of items inside the TreeView, an item template is used. This template uses a TextBlock that is bound to the EnglishName property of the CultureInfo class (code file UWPCultureDemo/MainPage.xaml):

```xml
<tvc:TreeView x:Name="treeView1"
    IsMultiSelectCheckBoxEnabled="False"
    ItemClickEnabled="True"
    SelectionChanged="TreeView1_ItemSelectionChanged">
    <tvc:TreeView.ItemTemplate>
        <DataTemplate>
            <StackPanel Orientation="Horizontal" Height="40"
                Margin="0,0,0,20"
                Tag="{Binding Depth, Converter={StaticResource IntegerToInConverter}}">
                <FontIcon x:Name="expandedCollapseChevron"
                    Glyph="{Binding IsExpanded,
                    Converter={StaticResource ExpandCollapseGlyphConverter}}"
                    Visibility="{Binding Data.SubCultures,
                    Converter={StaticResource EmptyToVisibilityConverter}}"
                    FontSize="12"
                    Margin="12,8,12,8"
                    FontFamily="Segoe MDL2 Assets" />
                <TextBlock Text="{Binding Data.CultureInfo.EnglishName}" />
            </StackPanel>
        </DataTemplate>
    </tvc:TreeView.ItemTemplate>
    <tvc:TreeView.ItemContainerTransitions>
        <TransitionCollection>
            <ContentThemeTransition />
            <ReorderThemeTransition />
            <EntranceThemeTransition IsStaggeringEnabled="False" />
        </TransitionCollection>
    </tvc:TreeView.ItemContainerTransitions>
</tvc:TreeView>
```

In the code-behind file, the TreeView is initialized by accessing the CultureData objects from the view-model. Using the CultureData objects, TreeNode objects are created for the TreeView. The TreeNode class defines a Data property where the CultureData object is assigned. The add method of the TreeNode allows adding child objects. Child objects are added by recursively invoking the local function AddSubNodes (code file UWPCultureDemo/MainPage.xaml.cs):

```csharp
protected override void OnNavigatedTo(NavigationEventArgs e)
{
    void AddSubNodes(TreeNode parent)
    {
        if (parent.Data is CultureData cd && cd.SubCultures != null)
        {
            foreach (var culture in cd.SubCultures)
            {
                var node = new TreeNode
                {
                    Data = culture,
                    ParentNode = parent
                };
                parent.Add(node);
                foreach (var subCulture in culture.SubCultures)
                {
                    AddSubNodes(node);
                }
            }
        }
    }

    base.OnNavigatedTo(e);
    var rootNodes = ViewModel.RootCultures.Select(cd => new TreeNode
    {
        Data = cd
    });

    foreach (var node in rootNodes)
    {
        treeView1.RootNodes.Add(node);
        AddSubNodes(node);
    }
}
```

When the user selects a node inside the tree, the handler of the SelectedItemChanged event of the TreeView is called. In the following code snippet, the handler is implemented in the method OnSelectionChanged. With the implementation, the SelectedCulture property of the associated ViewModel is set to the selected CultureData object (code file UWPCultureDemo/MainPage.xaml.cs):

```csharp
private void OnSelectionChanged(object sender, SelectionChangedEventArgs e)
{
    ViewModel.SelectedCulture =
    (treeView1.SelectedItem as TreeNode)?.Data as CultureData;
}
```

To display the values of the selected item, you use several TextBlock controls. These bind to the CultureInfo property of the CultureData class and in turn to properties of the CultureInfo type that is returned from CultureInfo, such as Name, IsNeutralCulture, EnglishName, NativeName, and so on. To convert a Boolean value, as returned from the IsNeutralCulture property, to a Visibility enumeration value, and to display calendar names, you use converters (XAML file UWPCultureDemo/CultureDetailVC.xaml):

```xml
<TextBlock Grid.Row="0" Grid.Column="0" Text="Culture Name: " />
<TextBlock Grid.Row="0" Grid.Column="1" ...
...
</ListBox>
```

To display the calendar text, you use an object that implements IValueConverter. Here is the implementation of the Convert method in the class CalendarTypeToCalendarInformationConverter. The implementation uses the class name and calendar type name to return a useful value for the calendar (code file WPFCultureDemo/Converters/CalendarTypeToCalendarInformationConverter.cs):

```csharp
public object Convert(object value, Type targetType, object parameter,
    string language)
{
    if (value is Calendar cal)
    {
        var calText = new StringBuilder(50);
        calText.Append(cal.ToString());
        calText.Remove(0, 21); // to remove the namespace
        calText.Replace("Calendar", "");

        if (cal is GregorianCalendar gregCal)
        {
            calText.Append($" {gregCal.CalendarType}");
        }

        return calText.ToString();
    }
    else
    {
        return null;
    }
}
```

The CultureData class contains properties to display sample information for number, date, and time formats. These properties are bound with the following TextBlock elements (XAML file WPFCultureDemo/CultureDetailUC.xaml):

```xml
<TextBlock Grid.Row="0" Grid.Column="0" Text="Number" />
<TextBlock Grid.Row="0" Grid.Column="1" Text="{x:Bind CultureData.NumberFormat.CurrencyGroupSeparator, Mode=OneWay}" />
<TextBlock Grid.Row="1" Grid.Column="0" Text="Short Date" />
<TextBlock Grid.Row="1" Grid.Column="1" Text="{x:Bind CultureData.DateTimeFormat.ShortDatePattern, Mode=OneWay}" />
<TextBlock Grid.Row="2" Grid.Column="0" Text="Full Date" />
<TextBlock Grid.Row="2" Grid.Column="1" Text="{x:Bind CultureData.DateTimeFormat.LongDatePattern, Mode=OneWay}" />
<TextBlock Grid.Row="3" Grid.Column="0" Grid.ColumnSpan="2" Text="Time" />
<TextBlock Grid.Row="4" Grid.Column="0" Grid.ColumnSpan="2" Text="{x:Bind CultureData.DateTimeFormat.LongTimePattern, Mode=OneWay}" />
<TextBlock Grid.Row="7" Grid.Column="0" Grid.ColumnSpan="3" Text="{x:Bind CultureData.RegionInfo.DisplayName, Mode=OneWay}" />
```

The information about the region is shown with the last part of the XAML code. The complete area is hidden if the RegionInfo is not available. The TextBlock elements bind the DisplayName, CurrencySymbol, ISOCurrencySymbol, and ISymbol properties of the RegionInfo type:

```xml
<Grid Grid.Row="6" Grid.Column="0" Grid.ColumnSpan="3"
    Visibility="{x:Bind CultureData.RegionInfo, Converter={StaticResource NullToVisibilityConverter}, Mode=OneWay}">
    <TextBlock Grid.Row="0" Grid.Column="0" Text="Region Information"
        Style="{StaticResource SubheaderTextBlockStyle}" />
    <TextBlock Grid.Row="0" Grid.Column="1" Text="{x:Bind CultureData.RegionInfo.DisplayName, Mode=OneWay}" />
    <TextBlock Grid.Row="1" Grid.Column="0" Text="CurrencySymbol" />
    <TextBlock Grid.Row="1" Grid.Column="1" Text="{x:Bind CultureData.RegionInfo.CurrencySymbol, Mode=OneWay}" />
</Grid>
