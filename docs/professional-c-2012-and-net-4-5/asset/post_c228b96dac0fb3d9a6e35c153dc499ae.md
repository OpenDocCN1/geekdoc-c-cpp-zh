
```
Racer = rr.Racer.FirstName + " + " + rr.Racer.LastName,
		Car = rr.Team.Name,
	}).Skip(currentPage * pageSize).Take(pageSize);
	}
}
private void OnPrevious(object sender, RoutedEventArgs e)
{
	if (currentPage > 0)
	{
		currentPage--;
		this.DataContext = Races;
	}
}
private void OnNext(object sender, RoutedEventArgs e)
{
	currentPage++;
	this.DataContext = Races;
}
}
```

Figure 36-18 shows the running application with the default grid styles and headers.

![](img/9fdff676649c44eb6299d9627f96c2c3_1204_0.png)

## Custom Columns

Setting the property AutoGenerateColumns of the DataGrid to False doesn't generate default columns.
You can create custom columns with the Columns property. You can also specify elements that derive from
DataGridColumn. You can use predefined classes, and DataGridTextColumn can be used to read and edit
text. DataGridHyperlinkColumn is for displaying hyperlinks. DataGridCheckBoxColumn displays a check
box for Boolean data. For a list of items in a column, you can use the DataGridComboBoxColumn. More
DataGridColumn types will be available in the future, but if you need a different representation now, you
can use the DataGridTemplateColumn to define and bind any elements you want.

The example code uses DataGridTextColumn elements that are bound to the Position and Racer properties. The Header property is set to a string for display. Of course, you can also use a template to define a complete custom header for the column (XAML file FormulaDemo/GrdUIC.xaml):

```xml
<DataGrid ItemsSource="{Binding}" AutoGenerateColumns="False">
    <DataGrid.Columns>
        <DataGridTextColumn Binding="{Binding Position, Mode=OneWay}"
            Header="Position" />
        <DataGridTextColumn Binding="{Binding Racer, Mode=OneWay}"
            Header="Racer" />
    </DataGrid.Columns>
</DataGrid>
```

## Row Details

When a row is selected, the DataGrid can display additional information for the row. This is done by specifying a RowDetailsTemplate with the DataGrid. A DataTemplate is assigned to the RowDetailsTemplate, which contains several TextBlock elements that display the car and points (XAML file FormulaDemo/GrdUIC.xaml):

```xml
<DataGrid.RowDetailsTemplate>
    <DataTemplate>
        <StackPanel Orientation="Horizontal">
            <TextBlock Text="Car: " Margin="5,0,0,0" />
            <TextBlock Text="{Binding Car}" Margin="5,0,0,0" />
            <TextBlock Text="Points: " Margin="5,0,0,0" />
            <TextBlock Text="{Binding Points}" />
        </StackPanel>
    </DataTemplate>
</DataGrid.RowDetailsTemplate>
```

## Grouping with the DataGrid

The Formula-1 races have several rows that contain the same information, such as the year and the country. For such data, grouping can be helpful to organize the information for the user.

For grouping, the CollectionViewSource can be used in XAML code. It also supports sorting and filtering. With code-behind you can also use the ListCollectionView class, which is used only by the CollectionViewSource.

CollectionViewSource is defined within a Resources collection. The source of CollectionViewSource is the result from an ObjectDataProvider. The ObjectDataProvider involves the GetRaces method of the F1Races type. This method has two int parameters that are assigned from the setMethodParameters collection. The CollectionViewSource uses two descriptions for grouping—first by the year property and then by the country property (XAML file FormulaDemo/GridGrouping.xaml):

```xml
<Grid.Resources>
    <ObjectDataProvider x:Key="races" ObjectType="{x:Type local:F1Races}"
        MethodName="GetRaces">
        <ObjectDataProvider.MethodParameters>
            <sys:Int32>0</sys:Int32>
            <sys:Int32>20</sys:Int32>
        </ObjectDataProvider.MethodParameters>
    </ObjectDataProvider>
    <CollectionViewSource x:Key="viewRaces"
        Source="{StaticResource races}">
        <CollectionViewSource.GroupDescriptions>
            <PropertyGroupDescription PropertyName="Year" />
            <PropertyGroupDescription PropertyName="Country" />
        </CollectionViewSource.GroupDescriptions>
    </CollectionViewSource>
</Grid.Resources>
```

How the group is displayed is defined with the DataGrid GroupStyle property. With the GroupStyle element you need to customize the ContainerStyle as well as the HeaderTemplate and the complete panel. To dynamically select the GroupStyle and header Style, you can also write a container style selector and a header template selector. It is very similar in functionality to the data template selector described earlier.

The GroupStyle in the example sets the ContainerStyle property of the GroupStyle element. With this style, the GroupItem is customized with a template. The GroupItem appears as the root element of a group when grouping is used. Displayed within the group is the name, using the Name property, and the number of items, using the ItemCount property. The third column of the Grid contains all the normal items using the ItemsPresenter. If the rows are grouped by country, the labels of the Name property will all have a different width, which doesn't look good. Therefore, the SharedSizeGroup property is set with the second column of the grid to ensure all items are the same size. The shared size scope needs to be set for all elements that have the same size. This is done in the dataGrid setting. IsSharedSizeScope="True":

```xml
<DataGrid.GroupStyle>
    <GroupStyle>
        <GroupStyle.ContainerStyle>
            <Style TargetType="{x:Type GroupItem}">
                <Setter Property="Template">
                    <Setter.Value>
                        <ControlTemplate>
                            <StackPanel Orientation="Horizontal" >
                                <Grid>
                                    <Grid.ColumnDefinitions>
                                        <ColumnDefinition SharedSizeGroup="LeftColumn" />
                                        <ColumnDefinition />
                                        <ColumnDefinition />
                                    </Grid.ColumnDefinitions>
                                    <Grid.RowDefinitions>
                                        <Label Grid.Column="0" Background="Yellow"
                                        Content="{Binding Path=Name}" />
                                        <Label Grid.Column="1" Content="{Binding ItemCount}" />
                                        <Label Grid.Column="2" HorizontalAlignment="Center"
                                        VerticalAlignment="Center"
                                        Content="VerticalAlignment=Center" />
                                    </Grid.RowDefinitions>
                                    <ItemsPresenter />
                                </Grid>
                            </StackPanel>
                        </ControlTemplate>
                    </Setter.Value>
                </Setter>
            </Style>
        </GroupStyle.ContainerStyle>
    </GroupStyle>
</DataGrid.GroupStyle>
```

The class F1Races that is used by the ObjectDataProvider uses LINQ to access the Formula1 database and returns a list of anonymous types with Year, Country, Position, Racer, Car, and Points properties. The Skip and Take methods are used to access part of the data (code file Formula1Demo/F1Races.cs):

```csharp
using System.Collections.Generic;
using System.Linq;

namespace Formula1Demo
{
    public class F1Races
    {
        private int lastPageSearched = -1;
        private IEnumerable<object> cache = null;
        private Formula1Entities data = new Formula1Entities();

        public IEnumerable<object> GetRaces(int page, int pageSize)
        {
            if (lastPageSearched == page)
                return cache;
            lastPageSearched = page;
            var q = from r in data.Races
                    from rr in r.RaceResults
                    orderby r.Date ascending
                    select new
                    {
                        Year = r.Date.Year,
                        Circuit = r.RaceCircuit.Country,
                        Position = r.Position,
                        Racer = rr.Racer.FirstName + " + " + rr.Racer.LastName,
                        Car = rr.Team.Name,
                        Points = rr.Points
                    }).Skip(page * pageSize).Take(pageSize);
            cache = q;
            return cache;
        }
    }
}
```

Now all that's left is for the user to set the page number and change the parameter of the ObjectDataProvider. In the user interface, a TextBox and a Button are defined (XAML file FormulaDemo/GridGroupingUC.xaml):

```xml
<StackPanel Orientation="Horizontal" Grid.Row="0">
    <TextBlock Margin="5" Padding="4" VerticalAlignment="Center">
        Page:
    </TextBlock>
    <TextBlock Margin="5" Padding="4" VerticalAlignment="Center"
        x:Name="TextPageNumber" Text="0" />
    <Button Click="OnGetPage">Get Page</Button>
</StackPanel>
```

The OnGetPage handler of the button in the code-behind accesses the ObjectDataProvider the first time the parameter of the method. It then invokes the Refresh method so the ObjectDataProvider requests the new page (code file FormulaDemo/GridGroupingUC.xaml.cs):

```csharp
private void OnGetPage(object sender, RoutedEventArgs e)
{
    int page = int.Parse(TextPageNumber.Text);
    var qdp = (sender as FrameworkElement).FindResource("races")
        as ObjectDataProvider;
    qdp.MethodParameters[0] = page;
    qdp.Refresh();
}
```

Running the application, you can see grouping and row detail information, as shown in Figure 36-19.

![](img/9fdff676649c44eb6299d9627f96c2c3_1207_0.png)

FIGURE 36-19

## Live Shaping

A new feature with WPF 4.5 is live shaping. You've seen the collection view source with its support for sorting, filtering, and grouping. However, if the collection changes over time in that sorting, filtering, or grouping returns different results, the CollectionViewSource didn't help—until now. For live shaping, a new interface, ICollectionViewLiveShaping, is
