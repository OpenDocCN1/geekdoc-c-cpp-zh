
through pages. In a simple scenario, only the ItemsSource property of the DataGrid needs to be assigned. By default, the DataGrid creates columns based on the properties of the bound data:

```xml
<UserControl x:Class="FormulaDemo.GridUC"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300">
    <Grid RowDefinitions="*">
        <Grid.RowDefinitions>
            <RepeatButton Margin="5" Click="OnPrevious">Previous</RepeatButton>
            <RepeatButton Margin="5" Click="OnNext">Next</RepeatButton>
        </Grid.RowDefinitions>
        <StackPanel Orientation="Horizontal" Grid.Row="0">
            <StackPanel Orientation="Horizontal">
                <Button Click="OnNext">Next</Button>
            </StackPanel>
        </StackPanel>
        <DataGrid Grid.Row="1" ItemsSource="{Binding}" />
    </Grid>
</UserControl>
```

code snippet Formula1Demo/GridUC.xaml

The code-behind uses the same Formula1 database as the previous TreeView example. The DataContext of the UserControl is set to the Races property. This property returns IEnumerable<object>. Instead of assigning a strongly typed enumeration, an object is used to make it possible to create an anonymous class with the LINQ query. The LINQ query creates the anonymous class with Year, Country, Position, Racer, and car properties and uses a compound to access Races and RaceResults. It also accesses other associations of Races to get country, racer, and team information. With the Skip() and Take() methods, paging functionality is implemented. The size of a page is fixed to 50 items, and the current page changes with the OnNext() and OnPrevious() handlers:

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using System.Windows.Controls;

namespace Formula1Demo
{
    public partial class GridUC : UserControl
    {
        private int currentPage = 0;
        private int pageSize = 50;
        public Formula1Entities data = new Formula1Entities();
        public GridUC()
        {
            InitializeComponent();
            this.DataContext = Races;
        }
        public IEnumerable<object> Races
        {
            get
            {
                return (from r in data.Races
                        from rr in r.RaceResults
                        orderby r.Date ascending
                        select new
                        {
                            Year = r.Date.Year,
                            Country = r.Circuit.Country,
                            Position = rr.Position,
                            Racer = rr.Racer.FirstName + " " + rr.Racer.LastName,
                            Car = rr.Team.Name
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
}
```

Figure 36-15 shows the running application with the default grid styles and headers.

In the next DataGrid example, the grid is customized with custom columns and grouping.

## Custom Columns

Setting the property AutoGenerateColumns of the DataGrid to False doesn’t generate default columns. You can create custom columns with the Column property. You can also specify elements that derive from DataGridColumn. Predefined classes exist that can be used. DataGridTextColumn can be used to read and edit text. DataGridHyperlinkColumn is for displaying hyperlinks. DataGridCheckBoxColumn displays a check box for Boolean data. For a list of items in a column you can use the DataGridComboBoxColumn. More DataGridColumn types will be available in the future, but if you need a different representation now, you can use the DataGridTemplateColumn to define and bind any elements you want.

The example code uses DataGridTextColumn elements that are bound to the Position and Racer properties. The header property is set to a string for display. Of course you can also use a template to define a complete custom header for the column:

```xml
<DataGrid ItemsSource="{Binding}" AutoGenerateColumns="False">
<DataGrid.Columns>
<DataGridTextColumn Binding="{Binding Position, Mode=OneWay}"
<DataGridTextColumn Header="Position" />
Binding="{Binding Racer, Mode=OneWay}"
</DataGridTextColumn>
</DataGrid.Columns>
</DataGrid>
```

code snippet Formula1Demo/GridUC.xaml.cs

![](img/70ec1e507fa16a933b9a183760a019c9_1130_0.png)

FIGURE 36-15

## Row Details

When a row is selected, the DataGrid can display additional information for the row. This is done by specifying a RowDetailsTemplate with the DataGrid. A DataTemplate is assigned to the RowDetailsTemplate which contains several TextBlock elements that display the car and points:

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

code snippet Formula1Demo/GridUC.xaml.cs

## Grouping with the DataGrid

The Formula-1 races have several rows that contain the same information, such as the year and the country. For such data, grouping can be helpful to organize the information for the user.

For grouping, the CollectionViewSource can be used in XAML code that supports grouping, sorting, and filtering. With code-behind you can also use the ListCollectionView class, which is used only by the CollectionViewSource.

CollectionViewSource is defined within a Resources collection. The source of CollectionViewSource is the result from an ObjectDataProvider. The objectDataProvider invokes the GetRaces() method of the F1Races type. This method has two int parameters that are assigned from the MethodParameters collection. The CollectionViewSource uses two descriptions for grouping, first by the Year property and then by the Country property:

```xml
<Grid.Resources>
<ObjectDataProvider x:Key="races" ObjectType="{x:Type local:F1Races}" MethodName="GetRaces">
<ObjectDataProvider.MethodParameters>
<sys:Int32>2007</sys:Int32>
<sys:Int32>20</sys:Int32>
</ObjectDataProvider.MethodParameters>
</ObjectDataProvider>
<CollectionViewSource x:Key="viewRaces" Source="{StaticResource races}">
<CollectionViewSource.GroupDescriptions>
<PropertyGroupDescription PropertyName="Year" />
<PropertyGroupDescription PropertyName="Country" />
</CollectionViewSource.GroupDescriptions>
</CollectionViewSource>
</Grid.Resources>
```

code snippet Formula1Demo/GridGroupingUC.xaml

How the group is displayed is defined with the DataGrid GroupStyle property. With the GroupStyle element you need to customize the ContainerStyle as well as the HeaderTemplate and the complete panel. To dynamically select the GroupStyle and HeaderStyle, you can also write a container style selector and a header template selector. It is very similar in functionality to the data template selector you've seen earlier.

The GroupStyle in the example sets the ContainerStyle property of the GroupStyle. With this style the GroupItem is customized with a template. The GroupItem appears as the root element of a group when grouping is used. Displayed within the group is the name property, and the number of items, using the ItemCount property. The third column of the grid contains all the normal items using the ItemsPresenter. If the rows are grouped by country, the labels of the Name property will all have a different width, which doesn't look good. Therefore, the SharedSizeGroup property is set with the second column of the grid to make all items the same size. The shared size scope needs to be set with all elements that have the same size. This is done in the DataGrid setting Grid.IsSharedSizeScope="True":

```xml
<DataGrid.GroupStyle>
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
                                </Grid.ColumnDefinitions>
                                <ContentControl Content="{Binding Path=Name}" />
                                <Label Grid.Column="1" Background="Yellow" Content="{Binding Name}" />
                                <Label Grid.Column="1" Content="{Binding ItemCount}" />
                            </Grid>
                            <Grid Grid.Column="2" HorizontalAlignment="Center" VerticalAlignment="Center">
                                <ItemsPresenter/>
                            </Grid>
                        </StackPanel>
                    </ControlTemplate>
                </Setter.Value>
            </Setter>
        </Style>
    </GroupStyle.ContainerStyle>
</DataGrid.GroupStyle>
```

The class F1Races that is used by the ObjectDataProvider uses LINQ to access the Formula1 database and returns a list of anonymous types with Year, Country, Position, Racer, Car, and Points properties. Again, the Skip() and Take() methods are used to access part of the data:

```csharp
using System.Collections.Generic;
using System.Linq;

namespace FormulaDemo
```
